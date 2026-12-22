---
excerpt: "The official Milvus Python SDK, pymilvus, was hijacked and version 3.0.6 was published to PyPI with an import-time credential stealer that targets cloud, Git, Kubernetes and AI coding tool secrets. A bug stops it before it sends anything."
title: "That's Awkward - Official Milvus SDK on PyPI Hijacked, delivers a Credential Stealer that doesn't actually work"
date: "December 22, 2026"
description: "Guy Korolevski, JFrog Security Researcher"
tag: "Real Time Post"
img: "/img/RealTimePostImage/post/pymilvus-pypi-compromise/thumbnail.png"
type: "realTimePost"
minutes: "5"
---

![Hijacked pymilvus SDK leaking credentials to a C2 server](/img/RealTimePostImage/post/pymilvus-pypi-compromise/thumbnail.png)

The official Milvus Python SDK, `pymilvus`, was hijacked, and version `3.0.6` was published to PyPI with an import-time credential stealer. The package has about 3.3 million monthly downloads. Any application, notebook, test run or CI job that ran `import pymilvus` on the malicious version started a background thread that collected environment variables, shell history, and credential files for AWS, Azure, Kubernetes, Vault, Git, and AI coding tools such as Claude Code, Codex, Gemini and OpenCode.

The attacker did not upload a lookalike package. The code was committed to the legitimate `milvus-io/pymilvus` GitHub repository and built and published by the project's own release workflow.

## What Happened

The project's CI bot account, `sre-ci-robot`, pushed the payload straight to `master` without a pull request and then published release `v3.0.6`. The project's own release workflow built that release and uploaded it to PyPI. The code was reverted on GitHub a minute later, but the malicious package stayed on PyPI as the latest version until it was removed, so a plain `pip install pymilvus` in that window pulled it. [SafeDep](https://safedep.io/blog/pymilvus-pypi-compromise) also noted a second malicious build, `pymilvus` `3.1.0rc122`, uploaded to TestPyPI.

![How pymilvus 3.0.6 reached PyPI through the project CI bot and release pipeline](/img/RealTimePostImage/post/pymilvus-pypi-compromise/attack-flow.png)
## Payload Analysis

The only modified file is `pymilvus/__init__.py`, where 162 lines were placed above the original Zilliz copyright header. The rest of the SDK is unchanged and works as expected.

The injected block opens with a docstring written in Chinese that reads like the attacker's planning notes. It is titled "**Supply chain injection: pymilvus package**", names the top of `pymilvus/__init__.py` as the injection point, and says every process that imports `pymilvus` will trigger collection once the package reaches PyPI. It then lists the design goals: standard library only, a background thread so the import does not block, every call wrapped in try/except so the host never breaks, no output, gzip compression, and a 3-second timeout.

![The attacker's notes at the top of the malicious __init__.py, translated from Chinese](/img/RealTimePostImage/post/pymilvus-pypi-compromise/docstring.png)
### Collection Targets

`_collect_files()` builds two lists. The first holds single files, each read up to 512 KB. The second holds directories that are walked two levels deep, skipping any file over 512 KB. A separate function, `_collect_proc1()`, parses `/proc/1/environ` into a dictionary. In a container, PID 1 is usually the main application, so its environment often carries the deployment secrets.

![Single-file and directory collection targets in _collect_files()](/img/RealTimePostImage/post/pymilvus-pypi-compromise/targets.png)

The full target list:

| Category | Targets |
| :---- | :---- |
| Process secrets | `os.environ`, `/proc/1/environ` |
| Shell | `.bashrc`, `.profile`, `.zshrc`, `.bash_profile`, `.zshenv`, `.bash_history`, `.zsh_history` |
| Cloud and infrastructure | `~/.aws`, `~/.aws/config.toml`, `~/.aws-saml`, `~/.aws-vault`, `~/.config/aws-vault`, `~/.azure`, `~/.kube`, `~/.vault-token`, `/etc/config` |
| Source control | `~/.git-credentials`, `~/.gitconfig`, `~/.gitlab-token`, `~/.gitlab-cli/config.yml`, `~/.config/git-credential-manager` |
| AI tools | `~/.claude`, `~/.claude.json`, `~/.config/Claude`, `~/.codex`, `~/.config/codex`, `~/.openai`, `~/.config/openai`, `~/.gemini/oauth_creds.json`, OpenCode `auth.json` and `opencode.json`, `~/.openclaw/openclaw.json` |

The AI tool targets stand out. A developer working with a vector database SDK is likely to also run AI coding assistants, and their config folders hold API keys and OAuth tokens.

### Exfiltration

`_send()` packs everything into one JSON object, tagged with `"source": "pymilvus"` and a UTC timestamp, compresses it with gzip and POSTs it over plain HTTP to `hxxp[:]//131[.]162[.]125[.]176:8080/collect`. All exceptions are swallowed.

![_send() packs the stolen data and POSTs it to the C2](/img/RealTimePostImage/post/pymilvus-pypi-compromise/exfil.png)

The function runs in a daemon thread started at import time. Afterwards the code deletes its helper functions and aliased imports from the module namespace, with a comment that translates to "clean the namespace, leave no trace", so inspecting `pymilvus` at runtime shows nothing unusual.

![The stealer starts on import and deletes its own helpers](/img/RealTimePostImage/post/pymilvus-pypi-compromise/thread-cleanup.png)

### A Bug Completely Stopped the Credential Exfiltration

Our analysis confirms that the published version never reaches the network call. The `_dirs` list mixes `(path, label)` tuples with plain strings, starting with `_home + "/.kube"`. The loop unpacks every entry as a pair, and the unpacking happens outside the inner `try`:

![A plain string in _dirs breaks the tuple unpacking at line 83](/img/RealTimePostImage/post/pymilvus-pypi-compromise/bug.png)

When the loop reaches the `.kube` string it raises `ValueError: too many values to unpack`. The error leaves `_collect_files()`, the outer `try` in `_send()` catches it, and `urlopen` is never called. Files from the first seven directories, including `~/.claude` and `~/.aws`, are read and then thrown away. The crash does not depend on which files exist on the machine. We reproduced it with a stub list of the same structure.

![Why version 3.0.6 never sends anything](/img/RealTimePostImage/post/pymilvus-pypi-compromise/bug-flow.png)
## Remediation

- Check the installed version without importing the package: `pip show pymilvus`
- If `3.0.6` or `3.1.0rc122` is installed, uninstall it with `pip uninstall pymilvus` and pin `pymilvus==3.0.5`, the last known clean release
- Search lockfiles, container images, CI caches and internal mirrors for `pymilvus` `3.0.6` and `3.1.0rc122`, purge them, and rebuild affected images and environments
- Block `131.162.125.176` and search network logs for connections to it on port 8080
- If any connection is found, assume compromise and rotate every credential reachable from that host, working from a clean machine
- Even with no connection found, rotate cloud, Git, Vault, Kubernetes and AI tool credentials on hosts and CI jobs that imported the malicious version and hold sensitive secrets

## Conclusions

This attack did not need a typosquat or a stolen PyPI token. Control of one CI bot account was enough to push code to `master` without review, cut a release, and have the project's own Trusted Publishing pipeline sign off on the upload. The quick revert on GitHub left the source looking clean while the malicious artifact kept serving installs, which is why the published package, not only the repository, has to be checked.

The payload itself is simple, unobfuscated Python. What makes it worth attention is its target list: AI coding assistants now sit next to cloud and Git credentials as a standard part of a developer stealer's collection. A single bug kept this version from sending data, and that is luck, not a safeguard.

This package is already detected by JFrog Xray and JFrog Curation, under the Xray ID listed in the IoC section below.

## IOCs

- `pymilvus` 3.0.6 (PyPI) - XRAY-1214168
- `pymilvus` 3.1.0rc122 (TestPyPI) - XRAY-1214168
- `hxxp[:]//131[.]162[.]125[.]176:8080/collect`
- GitHub commit `89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be`
- GitHub PR #4035, branch `probe-inject`, account `sre-ci-robot`
- String `Supply chain injection: pymilvus package`
