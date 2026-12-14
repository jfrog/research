---
excerpt: "A single slash in a Kubernetes ownerReferences name turns the garbage collector into an attacker's proxy. We built a PoC for CVE-2026-126533 (CVSS 8.8 High) that leaks the garbage collector's service account token."
title: "Garbage In, Tokens Out: CVE-2026-126533 PoC"
date: "December 14, 2026"
description: "Afek Berger, JFrog Security Researcher"
tag: "Real Time Post"
img: /img/RealTimePostImage/post/garbage-in-tokens-out/thumbnail.png
type: realTimePost
minutes: '8'
---

![](/img/RealTimePostImage/post/garbage-in-tokens-out/thumbnail.png)

JFrog security research team has monitored [CVE-2026-126533](https://www.cve.org/CVERecord?id=CVE-2026-126533), a 8.8 CVSS High vulnerability where **a single slash character in a field nobody validates** turns the cluster’s own garbage collector into an attacker’s proxy, and may **hand over its service account token**. 

We built the exploit from scratch in a lab to see exactly how far it goes, and successfully leaked the account service token by making the garbage collector return the `Authorization` header to a new pod we controlled.

# The Bug

Every object in Kubernetes can carry owner references, pointers to whatever created it. When an owner disappears, the garbage collector looks it up by name to decide whether to delete the orphan too. That lookup goes through client-go’s metadata client, which joins the namespace and name straight into a URL path with no format check at all, unlike an object’s own `metadata.name`. 

An owner reference name can be anything, including a `/`. That turns the lookup into a server-side request forgery, because a crafted name makes the garbage collector, which is a privileged client, send its request to the `pods`, `services` or `nodes` proxy subresource of the attacker’s choosing.

## Garbage collection

The garbage collector runs as part of kube-controller-manager, with its own service account, `generic-garbage-collector`, so it can delete orphaned objects across the whole cluster. 

That reach is the point, its `ClusterRole` grants `get`, `list`, `watch`, `patch`, `update` and `delete` on every resource, in every namespace, including Secrets. Nobody is supposed to be able to talk to it directly, the catch is that you don’t have to...

![](/img/RealTimePostImage/post/garbage-in-tokens-out/image1.png)

# PoC

## Setup

We built a `kubeadm` based cluster with `Kind`, running kube-controller-manager version 1.37.0, and provided our authenticated test user with a service account that has only privileges to create pods and config maps in its own namespace. No `pods/proxy`, no `secrets`, only `create`.

## First contact

Using this user, we deployed a pod we controlled, called `exfil`, and created a harmless looking config map with one crafted field: `ownerReferences[].name: "exfil/proxy"`. 

Kubernetes accepted it without question. The garbage collector picked it up almost immediately,asked for its owner, and the request that hit our pod surprisingly succeed:

```http
GET /
Host: 172.19.0.3:6443
User-Agent: kube-controller-manager/v1.37.0 (...) system:serviceaccount:kube-system:generic-garbage-collector
Referer: https://172.19.0.3:6443/api/v1/namespaces/tenant-a/pods/exfil/proxy
```

The `/` in the name had turned a lookup for a pod called `exfil` into a request to that pod’s own `proxy` subresource, resulting in the apiserver routing it straight to our container.

![](/img/RealTimePostImage/post/garbage-in-tokens-out/image2.png)

## Redirecting the token

Our pod was now fielding a request from the garbage collector itself, but the request carried no `Authorization` header. The apiserver’s authentication filter deletes that header right after it authenticates the caller by design, so it never reaches a proxied backend. A straight response told us nothing.

So instead, we changed our pod to answer with an HTTP redirect, pointing at a second pod we created and controlled on a different address. 

The kube-apiserver doesn’t follow a redirect from a proxy target itself, it hands the 302 straight back to whoever called it, which was the garbage collector’s own HTTP client that followed it (the way any client does: by building a brand new request straight to that second address), bypassing the apiserver entirely. 

That new request went out through the same client, the one whose transport attaches the garbage collector’s bearer token to everything it sends. As a result, the second pod’s logs had the `Authorization` header revealing the service account token:

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

Decoding the JWT gave us `sub: system:serviceaccount:kube-system:generic-garbage-collector`.

![](/img/RealTimePostImage/post/garbage-in-tokens-out/image3.png)

![](/img/RealTimePostImage/post/garbage-in-tokens-out/image4.png)

## Live run

> Now holding the service account token, we tried to access something our test user was never permitted to see. We created a Secret, `db-creds`, in an unrelated namespace and confirmed that our original service account was denied access. Then we repeated the request with the stolen token:

![](/img/RealTimePostImage/post/garbage-in-tokens-out/image5.jpg)

# What is the impact?

![](/img/RealTimePostImage/post/garbage-in-tokens-out/image6.png)

* **Exfiltrate secrets \-** Read every Secret in the cluster: in every namespace: database credentials, TLS keys, other workloads’ service account tokens, image pull secrets.  
* **Destructive operations \-** Delete anything: cluster wide, for denial of service.  
* **Rewrite a running workload \-** The token’s `patch`/`update` rights cover Deployments and DaemonSets, so editing a DaemonSet’s image or command runs your code on every node it schedules to.  
* 

# The Fix

The fix addresses the following:

**Untrusted names and redirects are blocked** ([23a97d7](https://github.com/kubernetes/kubernetes/commit/23a97d79e586c3b7c7506a79d1cf26d4de756c46)): client-go’s metadata client now rejects any name that isn’t a valid path segment, so a `/` can no longer redirect a lookup, and the garbage collector’s HTTP client refuses every redirect, so its token can’t follow one.

![](/img/RealTimePostImage/post/garbage-in-tokens-out/image7.png)

Backported to 1.37.4, 1.36.8 and 1.35.12 in [\#144793](https://github.com/kubernetes/kubernetes/pull/144793), [\#144794](https://github.com/kubernetes/kubernetes/pull/144794) and [\#144795](https://github.com/kubernetes/kubernetes/pull/144795).

![](/img/RealTimePostImage/post/garbage-in-tokens-out/image8.png)

# Am I vulnerable?

**If you have the following:**  
Kubernetes clusters that have all of the following attributes are affected.

**Versions:**

* kube-controller-manager 1.37.0 through 1.37.3  
* kube-controller-manager 1.36.0 through 1.36.7  
* kube-controller-manager 1.35.11 and earlier

Older, unsupported versions back to 1.12.0 are vulnerable too and get no fix.

**Configuration:**  
The garbage collector is enabled and authenticates with a bearer token. With `--use-service-account-credentials=true`, the kubeadm default we confirmed in our lab, that is its own service account token. Set to `false`, it uses kube-controller-manager’s own credentials, and a bearer token there leaks the same way.

**Environment:**  
An attacker needs an identity that can create objects with owner references and a pod they control. kube-controller-manager must also reach something other than the API server, because the token leaves through the redirect.

You are not exposed if the garbage collector is disabled, if kube-controller-manager runs with `--use-service-account-credentials=false` and authenticates with a client certificate, or if it has no network path to anything but the API server.

# Remediation

1. **Upgrade to kube-controller-manager 1.37.4, 1.36.8 or 1.35.12.**  
2. Until then, the advisory ships two ValidatingAdmissionPolicies. One rejects owner reference names that are exactly `.` or `..`, or contain `/` or `%`. It matches every resource and fails closed, so start in `Audit`/`Warn`, then `Deny`. The other denies proxy subresource requests from the garbage collector’s and kube-controller-manager’s identities.

# How Can JFrog Help?

<div align="center">

![JFrog Xray contextual analysis showing the vulnerable metadata client functions called in the scanned application](/img/RealTimePostImage/post/garbage-in-tokens-out/image9.png)

*Usage of the vulnerable metadata client that allows the SSRF*

</div>

JFrog is tracking vulnerabilities and helping organizations prepare to respond.  
JFrog Xray and Catalog already have CVE-2026-126533 (XRAY-1200281) in their vulnerability intelligence, helping teams identify these issues through their existing security workflows.

Additionally, our security team has deployed contextual scanners to determine the applicability of these CVEs for customers of JFrog Advanced Security.
