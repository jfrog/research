---
excerpt: "Malicious releases of the PyPI port scanner asyn-scan load a remote pickle that installs a Linux backdoor. The payload steals developer credentials and browser data, accepts shell commands through Telegram, and persists through cron."
title: "New evasion method spotted in PyPI: the malicious pickle in asyn-scan"
date: "December 16, 2026"
description: "Guy Korolevski, JFrog Security Researcher"
tag: "Real Time Post"
img: "/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/thumbnail.png"
type: "realTimePost"
minutes: "8"
---

![Port scanner delivering a malicious pickle, credential theft and remote control](/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/thumbnail.png)

While pickle model files are a well-known vector for arbitrary code execution within the HuggingFace ecosystem, it seems that this pickle-based attack surface has now extended to PyPI.

Malicious releases of the PyPI port scanner `asyn-scan` fetch a remote pickle that installs a Linux backdoor. The recovered payload steals developer credentials and browser data, accepts shell commands through Telegram, and persists through cron. We confirmed the loader in versions `1.4.0`, `1.4.1`,`1.4.2`, and `1.4.3` and reviewed every earlier release found in PyPI metadata and our package records to determine when it first appeared.

Version `1.4.1` starts the downloader from the scanner's banner routine but has an import error under a conventional package installation. Version `1.4.2` corrects that import and runs the loader as soon as the CLI module is imported, before argument parsing. Even requesting the command's help text can reach the malicious code if its undeclared `requests` dependency is available.

We disclosed this malicious package to PyPI on December 15th. 

![Delivery chain from the scanner CLI through a remote pickle and installer to the atila backdoor](/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/delivery-chain-light.png)

## Finding the first affected release

`asyn-scan` presents itself as a simple asynchronous TCP port scanner. Its code implements scanning against supplied hosts, optional service-banner collection, CIDR expansion and random IPv4 generation. Later versions add ASN lookups, output files and a raw SYN scanning mode. These features provide a functional application around the malicious addition.

Versions `1.0` through `1.1.0` do not contain the malicious payload. Versions `1.4.0` through `1.4.2`, all uploaded on December 15, 2026, contain the remote-pickle loader and are malicious.

## A dataset that executes a shell command

The loader in `1.4.2` retrieves a pickle from a public Forgejo repository and immediately passes the response to `pickle.loads`. Its code, with the malicious URL defanged, is:

![Python loader downloading and deserializing a remote pickle](/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/pickle-loader-light.png)

Pickle can reconstruct objects by calling functions specified in its input. The downloaded file uses that mechanism to execute a shell command, with no need for an additional `exec` call in the package source. Our analysis used pickle opcode disassembly without deserializing the object.

The 274-byte file identifies `subprocess.getoutput` with a `GLOBAL` opcode. It supplies a shell command as the function's argument and invokes it with `REDUCE`:

![Pickle opcodes invoking subprocess.getoutput with the installer command](/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/pickle-call-light.png)

The command downloads `install.sh` to `/tmp/install.sh`, tries wget if curl fails, and launches the file with Bash in the background. Curl follows redirects and disables certificate verification. The download and shell launch are separated by a semicolon, so the Bash invocation is attempted even if both download commands fail.

The downloaded `install.sh` changes to `/tmp`, retrieves `atila` from the same Forgejo repository, makes it executable with mode `777`, and starts it in the background:

![Shell installer downloading and launching atila](/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/shell-installer-light.png)

### Moving execution into the import path

In `1.4.0` and `1.4.1`, the scanner's banner function starts a thread targeting the loader. This places the download alongside a printed penguin and warnings about authorized scanning. Both releases use an absolute import of `cdn`, which generally fails to find the sibling module through the installed console entry point. Direct execution from the package directory, or a suitable Python search path, can still resolve it.

Version `1.4.2` changes the CLI import from `from cdn import dt` to `from .cdn import dt`. It also appends `dt()` to `cdn.py`. Importing `asyn_scan.cli` now imports `cdn.py` and calls the downloader before `main()` can parse arguments. The banner's background thread remains, allowing another attempt after argument parsing if the import-time call succeeds.

![Version 1.4.2 changes adding execution when the CLI module is imported](/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/import-trigger-light.png)

Plain `import asyn_scan` does not import `cdn`, and the build configuration has no malicious installation hook. The loader imports `requests` without declaring it as a package dependency, so the module must already be available for the download to run.

## The installer delivers a bundled Python backdoor

`atila` is a stripped Linux x86-64 ELF executable packaged with PyInstaller and Python 3.6. We extracted its archive and decompiled the application modules. Its entry script starts a persistence worker and then repeatedly starts workers for command handling, browser-data theft and secret collection:

```py
cr = threading.Thread(target=cron)
cr.start()
while True:
    un = uname_n()
    bot_send(f"machine name {un} listen ..")
    gc = threading.Thread(target=get_command)
    gc.start()
    dp = threading.Thread(target=dump)
    dp.start()
    sc = threading.Thread(target=secret)
    sc.start()
    time.sleep(30)
```

The loop is designed to repeat every 30 seconds, although network calls, exceptions and completion markers affect actual behavior. The bundle also contains `pay.py`, which defines a `__reduce__` method returning `subprocess.getoutput` and the same installer command found in the pickle. This corroborates how `dataset.pkl` was constructed.

The payload files were retrieved on December 15, 2026 from mutable `master`\-branch URLs. Their hashes identify the analyzed snapshot; they do not establish the contents served to every earlier package user.

## Telegram provides command execution and exfiltration

The backdoor embeds a Telegram bot token and hardcoded recipient chat ID. It polls `getUpdates` with `offset=-1`, takes the newest message's text and passes it to a function named `term`. That function executes the text through `subprocess.getoutput`; the result is returned to the bot with `sendMessage`.

![Telegram message text passed to a shell command](/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/telegram-shell-light.png)

There is no sender or incoming chat-ID validation in this path. The fixed recipient is chat ID `7127446120`, and the embedded bot ID is `8788643517`. The decompiled code and bytecode disassembly establish this command path; we did not contact the bot or validate its credentials.

### Developer and cloud credentials

The `secret` worker runs a list of shell commands and forwards each command's output through the bot. Its targets include:

- AWS credential and configuration files, Azure credentials, and the Vault token file.  
- SSH private keys, authorized keys, Git credentials and Git configuration.  
- npm, PyPI and Cargo configuration, plus GitHub CLI authentication data.  
- Environment variables, `.env`, generic token/API-key files and the first 50 lines of Bash history.  
- Configuration-directory listings and network identity information.

The code also contains a malformed command combining Anthropic and OpenAI paths. That string does not support a claim that credentials from those locations are successfully collected. The worker writes `/tmp/.file_secret` during its collection loop and checks for that marker on later attempts.

### Browser-data theft using an external utility

The `dump` worker downloads the Linux 64-bit release of HackBrowserData v1.2.0 from the public `moonD4rk/HackBrowserData` GitHub project. It disables TLS certificate verification for the request, extracts the archive under `/tmp/.dump_dir`, renames the utility to `hbd`, and invokes it with JSON output enabled:

```py
subprocess.getoutput("cd /tmp/.dump_dir ; ./hbd  -d  result -f json")
subprocess.getoutput("echo fd > /tmp/.file_dump")
send_doc()
```

The bot's `send_doc` function enumerates `/tmp/.dump_dir/result/*json` and uploads each file through Telegram's `sendDocument` endpoint. We did not fetch or execute HackBrowserData, and did not test which browser secrets it could decrypt on a victim system. The backdoor uses the legitimate project's release as a collection tool; its hosting location is not an attacker-owned C2 address.

## Persistence replaces the user's crontab

The `cron` worker installs an entry that retrieves and executes the same remote installer every minute. The command uses `crontab -`, replacing the current user's crontab with its supplied input. Existing scheduled jobs can be lost.

![Cron entry downloading and executing the installer every minute](/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/cron-persistence-light.png)

The malware inherits the privileges of the process that launched it. The scanner's raw SYN mode requires Linux and root, which could lead a user to run the CLI with elevated privileges and give the payload the same access. We found no separate privilege-escalation mechanism in the recovered application modules.

## Hosting the malware

Attackers are using various git solutions to serve their malware, it can be via GitHub or GitLab. In this case Forgejo Demo to host the malware repo, it contains all artifacts that were retrieved in our analysis, and more

![The logical/agent malware repository hosted on Forgejo Demo](/img/RealTimePostImage/post/port-scanner-to-telegram-backdoor/forgejo-malware-repository.png)

Furthermore, the user behind the git repository is the same user that uploaded the PyPI package. The repository's history shows intent by the attacker to use PyArmor as a way of hiding the malicious activity.

## Remediation

- Remove affected installations with `python -m pip uninstall asyn-scan` and remove versions `1.4.0`, `1.4.1` and `1.4.2` from dependency locks, build caches and internal mirrors.  
- If the malicious CLI or loader module ran, isolate the host and investigate it as a potential full compromise. The Telegram command path permits actions beyond the built-in theft routines.  
- Inspect the invoking user's crontab, including root's crontab if the scanner ran as root. Remove the remote-installer entry and restore legitimate jobs that were overwritten.  
- Preserve and investigate `/tmp/install.sh`, `/tmp/atila`, `/tmp/.dump_dir/`, `/tmp/.file_dump` and `/tmp/.file_secret`. Stop the malicious process and remove its artifacts after collecting evidence.  
- Rotate exposed developer, cloud, SSH, Git and package-registry credentials from a clean system. Revoke affected browser sessions and investigate environment variables and local secret files accessible to the compromised account.  
- Block the listed Forgejo payload paths and monitor for Telegram API traffic associated with the embedded bot. Scope any wider Telegram restriction to the organization's needs.

## Conclusions

Pickle file code execution is very common in HuggingFace, but here we see it is used in a PyPI package, attackers are constantly finding new ways to target developers and users. In this case penetration testers were specifically targeted, since the package advertises itself as a port scanner.

JFrog Xray and JFrog Curation detect these malicious releases under `XRAY-1205928`.

## IOCs

- `asyn-scan` (PyPI), versions `1.4.0`, `1.4.1`, `1.4.2`, `1.4.3` \- `XRAY-1205928`.  
- Payload repository: `hxxps[:]//v17[.]next[.]forgejo[.]org/logical/agent/raw/branch/master/`.  
- Pickle: `hxxps[:]//v17[.]next[.]forgejo[.]org/logical/agent/raw/branch/master/dataset.pkl`.  
- Installer: `hxxps[:]//v17[.]next[.]forgejo[.]org/logical/agent/raw/branch/master/install.sh`.  
- Executable: `hxxps[:]//v17[.]next[.]forgejo[.]org/logical/agent/raw/branch/master/dist/atila`.  
- Telegram C2/exfiltration: `hxxps[:]//api[.]telegram[.]org/bot<TOKEN>/getUpdates`, `sendMessage`, `sendDocument`; bot ID `8788643517`; recipient chat ID `7127446120`. The full embedded token is retained in the research evidence.  
- `dataset.pkl` SHA256: `92dcf9dda3b2aeee26fff24ca4a6efc6929f7bdea02a2b60604831f7f1e2cb56`.  
- `install.sh` SHA256: `340d32108f48a781cad59f138f941c89d0543fd849da43485b0fc8a945c6a426`.  
- `atila` SHA256: `36226d56df3e8ff3c3c4ae415e4ea43912093fe7db7eaf33e049a19105baaf43`.  
- Persistence and staging paths: `/tmp/install.sh`, `/tmp/atila`, `/tmp/.dump_dir/`, `/tmp/.file_dump`, `/tmp/.file_secret`; a per-minute cron entry that pipes the remote installer into Bash.
