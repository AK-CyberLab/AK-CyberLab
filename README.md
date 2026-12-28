# AK-CyberLab

Security tooling contributor. I find real, unclaimed bugs in popular open-source security scanners by comparing near-identical code paths within a project: when one file or function handles an edge case its siblings already handle, that's usually a live bug. Every fix below is verified with a real reproduction, before and after the change, not just a code read.

## Merged

| Project | Stars | Forks | PR | What it fixes |
|---|---|---|---|---|
| [Wapiti](https://github.com/wapiti-scanner/wapiti) | 1,945 | 299 | [#954](https://github.com/wapiti-scanner/wapiti/pull/954) | Fixes the Spring4Shell probe testing the wrong data on POST requests: it built its injection params from the GET query string even on the POST branch, so any target whose vulnerable parameter only lives in the POST body (the common case) never got tested at all. |

## In review

| Project | Stars | Forks | PR | What it fixes |
|---|---|---|---|---|
| [CyberChef](https://github.com/gchq/CyberChef) | 36,889 | 4,295 | [#3049](https://github.com/gchq/CyberChef/pull/3049) | Fixes the `From Octal` operation: a leading/trailing/doubled delimiter produced an empty token, which `parseInt` silently turned into a spurious null byte in the output. |
| [Impacket](https://github.com/fortra/impacket) | 16,412 | 4,027 | [#2431](https://github.com/fortra/impacket/pull/2431) | Fixes WinRM shell command injection into its own XML envelope: operator-typed commands containing `&`, `<`, or `>` produced invalid XML and silently dropped the command. |
| [ffuf](https://github.com/ffuf/ffuf) | 17,283 | 1,653 | [#984](https://github.com/ffuf/ffuf/pull/984) | Fixes corrupted markdown reports: the markdown writer imported `html/template` instead of `text/template`, so any URL or value containing `&`, `<`, or `>` got HTML-escaped into the output (`?a=1&b=2` became `?a=1&amp;b=2`). |
| [gobuster](https://github.com/OJ/gobuster) | 14,454 | 1,649 | [#685](https://github.com/OJ/gobuster/pull/685) | Fixes a false-negative in vhost discovery: dynamic content (timestamps, CSRF tokens, etc.) made exact-byte comparison reject valid virtual hosts. Switched to status-code + content-length comparison. |
| [feroxbuster](https://github.com/epi052/feroxbuster) | 8,249 | 649 | [#1356](https://github.com/epi052/feroxbuster/pull/1356) | Fixes a state-leak in 404-detection heuristics: sentry flags were scoped across all status-code groups instead of per group, so one group with no match could silently poison 404-filtering for every other group in the same scan. |
| [wafw00f](https://github.com/EnableSecurity/wafw00f) | 6,634 | 1,073 | [#276](https://github.com/EnableSecurity/wafw00f/pull/276) | Fixes a silently-disabled WAF-detection path: the Shieldon plugin passed its header-name and pattern arguments reversed, so the header-based check could never match, regardless of what the server sent. |
| [Nettacker](https://github.com/OWASP/Nettacker) | 5,850 | 1,344 | [#1858](https://github.com/OWASP/Nettacker/pull/1858) | Adds a detection module for a recent GitLab CVE. Checks the repository commits API for the vulnerable behavior directly, instead of matching a version string, and was verified against a vulnerable and a patched GitLab Docker build side by side. |

## Totals

8 PRs opened across 8 projects, spanning roughly 108,000 combined stars. 1 merged, 7 in review.
