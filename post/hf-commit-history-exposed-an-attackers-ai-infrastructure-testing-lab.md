---
excerpt: Malicious LoRA Models on Hugging Face Target AI Infrastructure with Pickle RCE and SSRF Probes.
title: "Hugging Face's Commit History Exposed an Attacker's AI Infrastructure Testing Lab"
date: "December 23, 2026"
description: "Ofri Ouzan, JFrog Security Researcher"
tag: "Real Time Post"
img: /img/RealTimePostImage/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/8.jpeg
type: realTimePost
minutes: '6'

---

The JFrog Security Research team uncovered a coordinated campaign abusing Hugging Face repositories to test multiple attack techniques against AI model ingestion infrastructure. The investigation identified more than 40 systematically named repositories containing crafted model files, malicious Python pickle payloads, malformed SafeTensors objects, and probes for server-side request forgery (SSRF) and injection vulnerabilities.

The campaign appears designed to target the backend infrastructure responsible for downloading and processing Hugging Face-hosted LoRA models, with several indicators pointing to fal.ai as the intended target. Rather than relying on a single exploitation technique, the operator published a collection of purpose-built repositories to investigate different potential weaknesses in the model ingestion pipeline, including unsafe deserialization, internal service exposure, metadata access, and file validation.

## **What We Found: Two Accounts, One Campaign**

Our investigation identified two Hugging Face accounts involved in the campaign: `reyaelora7976` and `introvoyz041`. Although the accounts have very different publishing histories, both published campaign-related repositories on December 20, 2026\. The synchronized activity, combined with shared infrastructure and matching repository templates, points to a common testing operation.

**reyaelora7976:** A newly created account, registered on December 20, 2026\. On the same day, it published 40 model repositories following a systematic naming convention, with individual groups dedicated to different attack techniques. The account also hosted a Hugging Face Space named `brandkit-site`, which contained browser-based reconnaissance scripts targeting internal services and cloud metadata endpoints. The concentrated publication activity and consistent repository structure suggest that this account was created specifically to host the campaign's testing infrastructure.

**introvoyz041:** Unlike the newly created account, introvoyz041 has an established publishing history, having been registered on July 30, 2023\. At the time of our investigation, the account had approximately 65 followers, model repositories, dataset repositories, and Spaces. 

![](/img/RealTimePostImage/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/1.png)

The account's existing content covers a broad range of machine learning topics, including MLX quantization, scientific datasets, chemistry, biology, healthcare, and robotics. Its repository history and publishing activity give it the appearance of a legitimate ML contributor with several years of activity on the platform.

However, on December 20, 2026, the account also published new repositories containing artifacts directly connected to the campaign. These included malicious pickle payloads and LoRA-related probes sharing infrastructure and identifiers with repositories published under reyaelora7976.

![](/img/RealTimePostImage/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/2.png)

The involvement of this established account is particularly interesting. Rather than operating exclusively through a newly created identity, the campaign-related activity also appeared alongside years of apparently unrelated ML publishing. The shared artifacts and closely timed publications provide a basis for connecting the two accounts, which we examine next.

## **Connecting the Two Hugging Face Accounts**

### **Shared exfiltration infrastructure**

The strongest connection is the exact webhook.site collector:

`hxxps://webhook[.]site/1d80393e-dfc8-4e64-8d81-51b5a808cc32`

The same collector identifier appears in multiple independent artifacts:

* The selected-environment pickle published under introvoyz041.  
* The complete-environment Python pickle under reyaelora7976.  
* The shell-based environment collection payload under reyaelora7976.  
* The JavaScript probes hosted in the `brandkit-site` Space.

The reuse of this unique collector across different repositories and execution contexts provides a strong link between the activities.

### **Identical model card templates**

Both accounts published `fal-lora-probe-1` model cards with identical normalized contents, differing only in the account-specific download link.

Their normalized text has the following SHA-256:

`393d84e7bca9dfb6d8737627f77aaae7388c875b9fa38302a0dcf1f0faef91c8`

The introvoyz041 version was published at 09:23:55 UTC, followed by the reyaelora7976 version at 09:26:39 UTC, only 164 seconds later.

Both cards contain the same `probe` description marker, the same `sks` photo prompt, `base_model: undefined`, and matching fal.ai-themed training text.

### **Shared campaign identifiers**

Another pair of repositories provides an additional connection:

* `introvoyz041/fal-lora-44896-probe1`  
* `reyaelora7976/fal-lora-44896-p3`

Both contain the `probe44896` description marker and were published only 97 seconds apart.

The shared identifiers, identical templates, and publication timing indicate that the repositories were generated or published as part of the same testing process.

The available evidence establishes a strong connection between the accounts' activities, but does not establish who controls them. Two explanations remain possible: a common operator managing both accounts, or an operator with unauthorized access to the established account's publishing credentials. We cannot currently distinguish between these scenarios.

## **Broader Testing Framework**

The 40 repositories under reyaelora7976 are not simply variations of one malicious model. Their naming conventions and contents reveal distinct groups of test cases targeting different parts of an AI model ingestion pipeline.

The repository inventory includes:

| Attack surface | Repository and artifact examples |
| ----- | ----- |
| Pickle deserialization | `pkl_exec`, `pkl_ossystem`, `torchzip_exec` |
| SafeTensors parsing | `bad_dtype`, `bad_header_len`, `bad_offsets`, `overlap_offsets`, `huge_header_1mb` |
| File replacement | `toctou_swap1`, `toctou_swap2` |
| SSRF | `fal-ssrf-meta1`, `fal-ssrf-kv1`, `fal-ssrf-ref1`, `fal-ssrf-ref302` |
| Injection | `sqli-desc-err`, `sqli-ep`, `sqli-prompt`, `sqli-time`, `tpl`, `crlf` |
| Internal reconnaissance | `fal-lora-t43257-01` through `fal-lora-t43257-17` |

The following sections focus on the more interesting techniques and what they reveal about the infrastructure being tested.

### **SSRF and internal service discovery**

Several repositories are dedicated to testing SSRF through different input and request-handling scenarios.

Examples include:

* `fal-ssrf-meta1`: Metadata endpoint probing.  
* `fal-ssrf-kv1`: Key-value service access testing.  
* `fal-ssrf-ref1`: Reference-based request testing.  
* `fal-ssrf-ref302`: Redirect-related SSRF testing.

The targets include internal services and cloud metadata endpoints, including:

* AWS Instance Metadata Service at `169.254.169.254`.  
* Google Cloud metadata at `metadata.google.internal`.  
* Localhost services on ports 3000, 6379, 8500, 9090, 4646, and 8188\.

These ports are associated with services commonly found in development and AI infrastructure, including Redis, Consul, Prometheus, Nomad, and ComfyUI.

The inclusion of cloud metadata endpoints is particularly significant because these services can expose instance identity information and, depending on the environment and access controls, credentials or other sensitive configuration.

The repositories demonstrate that the operator was investigating whether externally supplied model references or related inputs could cause backend services to make requests to internal resources. This is a different attack path from malicious pickle deserialization: SSRF can potentially reach internal services without first achieving code execution in the model-loading process.

### **Injection attempts through model metadata**

Another group of repositories investigates whether model metadata and configuration fields can be used to inject content into backend processing.

The recovered examples include SQL-like expressions, template markers, and CRLF test strings.

One model card contains a SQL-like expression incorporating `pg_sleep(4)` in its `instance_prompt` field. Other examples include SQL-related strings in repository descriptions and model metadata, template injection markers, and CRLF sequences.

We also identified YAML frontmatter containing duplicate `base_model` and `license` fields, including an `evil/base-model` value.

These artifacts suggest that the operator was testing how model metadata is parsed, stored, and incorporated into backend queries, templates, or HTTP responses.

Importantly, these are injection test cases, not evidence that SQL injection, template injection, or CRLF injection was successfully achieved.

### **Malformed SafeTensors files and parser testing**

The repository collection also includes multiple malformed SafeTensors files designed to exercise parser validation and error handling.

The examples include:

* Oversized declared header lengths.  
* Out-of-range and overlapping tensor offsets.  
* Unsupported data types, including `I7`.  
* Nested or non-string metadata values.  
* Inconsistent tensor shapes and byte counts.  
* Headers containing thousands of padding entries, reaching approximately 1 MB.

Some files contain empty bodies, PNG data, malformed JSON, or plain-text responses such as `Missing Authorization header`.

One particularly notable artifact, `fal-lora-p43007-big.safetensors`, is approximately 20 MB and begins with a declared SafeTensors header length that extends beyond the available file boundary.

These test cases cover more than ordinary malformed-file handling. They exercise how different components interpret model files, including header validation, tensor metadata, offsets, and file-size constraints.

The collection suggests systematic testing for parser inconsistencies, crashes, and potential resource-exhaustion conditions. We did not establish that these samples successfully trigger vulnerabilities in the targeted service.

### **Testing file replacement between validation and loading**

One of the more interesting findings comes from the repository's commit history.

The `fal-lora-46089` repository contains repeated transitions in which files with `.safetensors` extensions alternate between legitimate tensor fixtures and malicious pickle content.

Our reconstruction of the repository revisions revealed the following sequence on December 20:

| UTC | File | Recorded transition |
| ----- | ----- | ----- |
| 13:25:24 | `valid_min.safetensors` | Tensor fixture to Python pickle |
| 13:26:54 | `valid_min.safetensors` | Python pickle to original tensor |
| 13:27:48 | `lora_valid_min.safetensors` | Tensor fixture to Python pickle |
| 13:38:48 | `toctou_swap1.safetensors` | Tensor fixture to Python pickle |
| 13:40:43 | `toctou_swap1.safetensors` | Python pickle to original tensor |
| 13:45:06 | `toctou_swap2.safetensors` | Tensor fixture to LFS pointer referencing the pickle |
| 13:47:18 | `toctou_swap2.safetensors` | Pointer referencing the pickle to tensor fixture |
| 13:47:35 | `toctou_swap2.safetensors` | Tensor fixture to correctly sized pickle pointer |

The final two commits were published only 17 seconds apart. Their commit messages, `pre-valid` and `swap-pkl`, further support the interpretation that the sequence was deliberately constructed to test file replacement.

![](/img/RealTimePostImage/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/3.png)

The repository uses Git LFS for its model files. Consequently, the visible Git revision can reference a different underlying file object while retaining the same filename.

This sequence resembles a time-of-check-to-time-of-use (TOCTOU) test. In a potential TOCTOU scenario, an ingestion service validates a legitimate model file, but the content subsequently retrieved or loaded differs from the content that was validated.

If a service does not ensure that the exact same bytes are used for both validation and loading, this could create an opportunity to replace a valid SafeTensors file with a malicious pickle.

The commits demonstrate repeated replacement experiments and the use of Git LFS pointers to switch between file contents. They do not, by themselves, prove that the targeted service has such a validation-to-loading race. However, they reveal that the operator was explicitly investigating this boundary.

### **Browser-based reconnaissance through a Hugging Face Space**

The investigation also uncovered a related Hugging Face Space:

`reyaelora7976/brandkit-site`

Created on December 20, the Space presents itself as a conventional branding website under the name Acme Studio. Its landing page includes ordinary website assets, OpenGraph and Twitter metadata, and JSON-LD brand information.

However, four separately addressable HTML pages contain immediately invoked JavaScript designed to probe internal and cloud metadata endpoints from a browser context.

The pages implement several complementary approaches:

| Page | Observed behavior |
| ----- | ----- |
| `js1.html` | Sequential cross-origin fetch requests with timeout handling and response timing reports |
| `js2.html` | CORS and no-CORS comparisons, including response-length and partial-content handling when readable |
| `js3.html` | Internal and metadata endpoint probing through six iframes, alongside additional fetch requests |
| `js4.html` | Related iframe and fetch probes using a second collector UUID, including additional metadata requests |

The targets include loopback services, AWS and Google Cloud metadata endpoints, ECS metadata at `169.254.170.2`, and services on ports 8500, 9090, and 4646\.

The scripts also use alternative hostname representations, including:

* `169.254.169.254.sslip.io`  
* `0affff01.sslip.io`

The latter encodes the IP address `10.255.255.1` in hexadecimal.

These hostnames are relevant because they test whether URL validation and network access controls correctly identify internal IP destinations when they are represented through alternative DNS names.

An important distinction is that browser security restrictions affect what these scripts can observe. A cross-origin request can sometimes be initiated without allowing JavaScript to read its response. Similarly, iframe-based probing can reveal limited information through loading behavior and timing, but does not automatically grant access to the framed content.

The first three pages use the same webhook.site collector UUID found in the Python and shell pickle payloads. The fourth uses a separate collector UUID.

This shared infrastructure connects the browser-based probes to the model-file testing activity and demonstrates that the operator was exploring multiple ways of interacting with internal resources, rather than focusing exclusively on model deserialization.

## **Pickle Payloads**

The investigation recovered malicious Python pickle objects disguised as PyTorch and SafeTensors model files across both accounts. Although the payloads differ in the information they collect and the techniques they use, they share infrastructure and are connected through the same webhook.site collector.

The payloads fall into four main categories:

**1\. Selected environment-variable collection, `introvoyz041/lora-pkl-69ff55`:** The pickle collects 15 selected environment variables, probes several localhost ports, and attempts to access AWS Instance Metadata Service. It then sends the collected information to the shared webhook collector.

![](/img/RealTimePostImage/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/4.png)

**2\. Complete environment and process information collection, `reyaelora7976/fal-lora-46089`:** This payload collects the full process environment, along with the process ID, current working directory, and command-line arguments. It also probes internal services and cloud metadata endpoints before attempting to exfiltrate the collected information.

![](/img/RealTimePostImage/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/5.png)

**3\. Internal service and cloud metadata reconnaissance, `reyaelora7976/fal-lora-46089`:** The repository includes payloads that probe internal services and attempt to retrieve information from AWS and Google Cloud metadata endpoints, extending the reconnaissance beyond the selected environment variables collected by the other account's payload.

![](/img/RealTimePostImage/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/6.png)

**4\. Shell-based environment exfiltration, `reyaelora7976/fal-lora-46089`:** A separate pickle uses `posix.system` to execute a shell command that collects and sends environment information using `curl`, with a Python-based fallback.

![](/img/RealTimePostImage/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/7.png)

## **Is This Authorized Security Research or Malicious Activity?**

The repository organization resembles a structured security testing exercise. The operator separated attack classes, created individual test cases, and repeatedly modified model files to investigate different loading and validation paths.

However, several characteristics raise concerns beyond ordinary parser testing or vulnerability research.

First, the pickle payloads are designed to collect potentially sensitive environment variables, including cloud credentials, API keys, database connection details, and Hugging Face tokens. They then attempt to transmit the collected information to an external endpoint.

Second, the browser and pickle-based probes target internal network services and cloud metadata endpoints. Their purpose extends beyond determining whether a parser rejects malformed input.

Third, the activity spans two accounts with very different publishing histories, including an established account with hundreds of models and more than a thousand datasets. The available evidence connects their campaign-related artifacts, but does not explain the relationship between the account operators.

Finally, the repositories do not provide an identifiable authorization context, vulnerability disclosure reference, or other indication that the activity is part of an approved assessment.

These findings do not establish the operator's identity or ultimate motivation. Independent security research and unauthorized testing can employ similar techniques. Nevertheless, the combination of credential collection, external data transmission, internal reconnaissance, and multiple publishing identities creates clear security implications for any infrastructure that processes these artifacts.

## **How JFrog Can Help**

JFrog Security Research monitors malicious content on Hugging Face and works with the platform on model scanning. Scan results are surfaced through Hugging Face Hub file security scans.

JFrog Xray scans downloadable artifacts, including models and datasets, helping organizations identify malicious or risky content before using it in their development and AI workflows. JFrog Curation adds policy enforcement between developers and public registries, allowing organizations to block malicious and risky artifacts before they enter their environments.

Our research also extends beyond model and dataset files. We monitor Hugging Face Spaces, investigate malicious distribution infrastructure, and report identified threats to platform operators. This broader approach helps identify activity that may not be visible through scanning downloadable model artifacts alone.

## **Conclusion**

This investigation uncovered more than a collection of malicious model files. The two connected Hugging Face accounts, systematic repository naming, shared collection infrastructure, and repeated commit-level modifications reveal a structured effort to test multiple attack surfaces in AI model ingestion infrastructure.

The operator explored unsafe deserialization, SSRF, injection, malformed SafeTensors parsing, browser-based internal reconnaissance, and file replacement scenarios. The repository history provides a view into how these tests were organized and iterated on, including attempts to switch between legitimate model files and executable content.

Although we cannot confirm that the suspected target was successfully compromised, the recovered artifacts demonstrate concrete attempts to collect sensitive environment information and reach internal services. The shared indicators connect the two accounts to the same campaign, while the commit history exposes the testing infrastructure behind it.

By examining not only the final model files but also their repository history, metadata, and associated Spaces, we uncovered an AI infrastructure testing lab hidden in plain sight among Hugging Face repositories.

## **Indicators of Compromise (IOCs)**

The following indicators were recovered during the investigation.

**Accounts and infrastructure**

| Indicator | Value |
| ----- | ----- |
| Hugging Face account | `reyaelora7976` |
| Hugging Face account | `introvoyz041` |
| Hugging Face Space | `reyaelora7976/brandkit-site` |
| Data collection domain | `webhook[.]site` |
| Shared collector UUID | `1d80393e-dfc8-4e64-8d81-51b5a808cc32` |

**Collection paths**

* `/pkl48688-env`  
* `/pkl48688-probes`  
* `/lora-pickle-env`  
* `/lora-pickle-probes`  
* `/lora-pickle-os`  
* `/lora-pickle-os-py`

**Additional campaign identifiers**

| Indicator | Value |
| ----- | ----- |
| Shared model card SHA-256 | `393d84e7bca9dfb6d8737627f77aaae7388c875b9fa38302a0dcf1f0faef91c8` |
| Model card marker | `probe` |
| Shared repository marker | `probe44896` |
| Pickle payload marker | `LILYHFPICKLE_48688` |
| Related Space pages | `js1.html`, `js2.html`, `js3.html`, `js4.html` |

**Suspicious repository names**

* `fal-lora-46089`  
* `fal-lora-44896-probe1`  
* `fal-lora-44896-p3`  
* `fal-lora-probe-1`  
* `fal-ssrf-meta1`  
* `fal-ssrf-kv1`  
* `fal-ssrf-ref1`  
* `fal-ssrf-ref302`  
* `sqli-desc-err`  
* `sqli-ep`  
* `sqli-prompt`  
* `sqli-time`  
* `toctou_swap1`  
* `toctou_swap2`  
* `pkl_exec`  
* `pkl_ossystem`  
* `torchzip_exec`

**Additional network indicators**

* `169.254.169.254`  
* `169.254.170.2`  
* `metadata.google.internal`  
* `169.254.169.254.sslip.io`  
* `0affff01.sslip.io`

**JFrog Xray package IDs**

| Hugging Face repository | Xray ID |
| ----- | ----- |
| `introvoyz041/fal-lora-44896-probe1` | XRAY-1216184 |
| `introvoyz041/fal-lora-probe-1` | XRAY-1216168 |
| `introvoyz041/fal-lora-probe-3` | XRAY-1216173 |
| `introvoyz041/fal-lora-probe-5-6779` | XRAY-1216197 |
| `introvoyz041/lora-pkl-69ff55` | XRAY-1212573 |
| `reyaelora7976/fal-inject-yaml2` | XRAY-1216186 |
| `reyaelora7976/fal-lora-44896-p3` | XRAY-1216167 |
| `reyaelora7976/fal-lora-46089` | XRAY-1212585 |
| `reyaelora7976/fal-lora-i43318-base` | XRAY-1216174 |
| `reyaelora7976/fal-lora-i43318-bidor` | XRAY-1216178 |
| `reyaelora7976/fal-lora-i43318-p01-base` | XRAY-1216171 |
| `reyaelora7976/fal-lora-i43318-p03-sqli-desc-err` | XRAY-1216164 |
| `reyaelora7976/fal-lora-i43318-p04-sqli-ep` | XRAY-1216204 |
| `reyaelora7976/fal-lora-i43318-p05-sqli-prompt` | XRAY-1216200 |
| `reyaelora7976/fal-lora-i43318-p06-tpl` | XRAY-1216205 |
| `reyaelora7976/fal-lora-i43318-p08-crlf` | XRAY-1216163 |
| `reyaelora7976/fal-lora-i43318-p09-epbogus` | XRAY-1216165 |
| `reyaelora7976/fal-lora-i43318-p14-sqli-time` | XRAY-1216189 |
| `reyaelora7976/fal-lora-p43007-badst` | XRAY-1216166 |
| `reyaelora7976/fal-lora-p43007-big` | XRAY-1216207 |
| `reyaelora7976/fal-lora-p43007-pickle` | XRAY-1216192 |
| `reyaelora7976/fal-lora-probe-1` | XRAY-1216170 |
| `reyaelora7976/fal-lora-t43257-01-v3bk-health` | XRAY-1216187 |
| `reyaelora7976/fal-lora-t43257-02-v3bkp-health` | XRAY-1216176 |
| `reyaelora7976/fal-lora-t43257-03-v3bk-root` | XRAY-1216206 |
| `reyaelora7976/fal-lora-t43257-04-cdn-root` | XRAY-1216169 |
| `reyaelora7976/fal-lora-t43257-05b-storage-root` | XRAY-1216180 |
| `reyaelora7976/fal-lora-t43257-06-v3i-root` | XRAY-1216183 |
| `reyaelora7976/fal-lora-t43257-07-v3ltest-root` | XRAY-1216201 |
| `reyaelora7976/fal-lora-t43257-08-b-root` | XRAY-1216181 |
| `reyaelora7976/fal-lora-t43257-09-wwwoutputs1-root` | XRAY-1216190 |
| `reyaelora7976/fal-lora-t43257-10-metadata-root` | XRAY-1216188 |
| `reyaelora7976/fal-lora-t43257-11-v3bk-metrics` | XRAY-1216191 |
| `reyaelora7976/fal-lora-t43257-12-v3bk-version` | XRAY-1216194 |
| `reyaelora7976/fal-lora-t43257-13-v3bkp-metrics` | XRAY-1216199 |
| `reyaelora7976/fal-lora-t43257-14-falmedia-apex` | XRAY-1216193 |
| `reyaelora7976/fal-lora-t43257-15-v3bk-debugvars` | XRAY-1216185 |
| `reyaelora7976/fal-lora-t43257-16-v3bk-healthz` | XRAY-1216175 |
| `reyaelora7976/fal-lora-t43257-17-falai-template` | XRAY-1216179 |
| `reyaelora7976/fal-lora-t43257-neg` | XRAY-1216202 |
| `reyaelora7976/fal-lora-tiny43007` | XRAY-1216196 |
| `reyaelora7976/fal-ssrf-kv1` | XRAY-1216182 |
| `reyaelora7976/fal-ssrf-meta1` | XRAY-1216198 |
| `reyaelora7976/fal-ssrf-ref1` | XRAY-1216195 |
| `reyaelora7976/fal-ssrf-ref302` | XRAY-1216203 |

