# Updates and Network Diagnostics

UGSP has two separate update mechanisms.

## Application release check
Open **About** and press **Check for updates**. UGSP checks the public GitHub Releases endpoint over HTTPS and compares stable version numbers. The application also performs periodic checks when due; version 0.6.0 uses a 30-day interval between automatic checks. The time and result of the last attempt are stored locally. A version check is not an installation.

The current/latest version message indicates whether an update is available, the installed version is current, or a check could not be completed. HTTP 404 can mean that no public release exists or the endpoint is unavailable; it does not by itself prove a loss of internet connectivity.

![Successful release check](images/update-success.png)

## Network diagnostics
When connection checks fail, the application can display four stages:

| Stage | Meaning |
| --- | --- |
| UGSP | Local application check. |
| Router | Detected default gateway and reachability check. |
| World | External connectivity probes. |
| Update | Result for the release service. |

A stage marked unverified is not proof of failure; firewalls or blocked ping can affect the result. The diagram is normally hidden when diagnostics are unnecessary. Restore your connection and repeat the check.

## Installing updates
The official DEB configures a signed APT repository. Use your normal package manager or `sudo apt update` followed by `sudo apt install ubuntu-gnome-starter-pack`. The source is restricted to UGSP package names through APT preferences; do not disable signature verification.

During release publication, CDN caches may temporarily serve older signed metadata. APT will continue to rely on valid signed indices. Retry later if the website announces a version before the package index is refreshed. Do not bypass APT verification or edit its trusted keys to work around a cache delay.

---

[Back to Wiki Home](https://github.com/Odee1978/ugsp/wiki/Home)
