# AK-CyberLab

Security tooling contributor. I find real, unclaimed bugs in popular open-source security scanners by comparing near-identical code paths within a project: when one file or function handles an edge case its siblings already handle, that's usually a live bug. Every fix below is verified with a real reproduction, before and after the change, not just a code read.

## Contributions

| Project | PR | Status | What it fixes |
|---|---|---|---|
| [Nettacker](https://github.com/OWASP/Nettacker) | [#1858](https://github.com/OWASP/Nettacker/pull/1858) | 🟢 Open | Adds a detection module for a recent GitLab CVE. Checks the repository commits API for the vulnerable behavior directly, instead of matching a version string, and was verified against a vulnerable and a patched GitLab Docker build side by side. |
| [Wapiti](https://github.com/wapiti-scanner/wapiti) | [#954](https://github.com/wapiti-scanner/wapiti/pull/954) | ✅ Merged | Fixes the Spring4Shell probe testing the wrong data on POST requests: it built its injection params from the GET query string even on the POST branch, so any target whose vulnerable parameter only lives in the POST body (the common case) never got tested at all. |
| [gobuster](https://github.com/OJ/gobuster) | [#685](https://github.com/OJ/gobuster/pull/685) | 🟢 Open | Fixes a false-negative in vhost discovery: dynamic content (timestamps, CSRF tokens, etc.) made exact-byte comparison reject valid virtual hosts. Switched to status-code + content-length comparison. |
| [Impacket](https://github.com/fortra/impacket) | [#2431](https://github.com/fortra/impacket/pull/2431) | 🟢 Open | Fixes WinRM shell command injection into its own XML envelope: operator-typed commands containing `&`, `<`, or `>` produced invalid XML and silently dropped the command. |
| [CyberChef](https://github.com/gchq/CyberChef) | [#3049](https://github.com/gchq/CyberChef/pull/3049) | 🟢 Open | Fixes the `From Octal` operation: a leading/trailing/doubled delimiter produced an empty token, which `parseInt` silently turned into a spurious null byte in the output. |
| [feroxbuster](https://github.com/epi052/feroxbuster) | [#1356](https://github.com/epi052/feroxbuster/pull/1356) | 🟢 Open | Fixes a state-leak in 404-detection heuristics: sentry flags were scoped across all status-code groups instead of per group, so one group with no match could silently poison 404-filtering for every other group in the same scan. |
| [ffuf](https://github.com/ffuf/ffuf) | [#984](https://github.com/ffuf/ffuf/pull/984) | 🟢 Open | Fixes corrupted markdown reports: the markdown writer imported `html/template` instead of `text/template`, so any URL or value containing `&`, `<`, or `>` got HTML-escaped into the output (`?a=1&b=2` became `?a=1&amp;b=2`). |
| [wafw00f](https://github.com/EnableSecurity/wafw00f) | [#276](https://github.com/EnableSecurity/wafw00f/pull/276) | 🟢 Open | Fixes a silently-disabled WAF-detection path: the Shieldon plugin passed its header-name and pattern arguments reversed, so the header-based check could never match, regardless of what the server sent. |
