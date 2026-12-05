# Settings

## Language
Select a language from the drop-down list. Changes are applied immediately to supported interface strings and regional formatting. The selection is remembered locally. Version 0.6.0 includes English (UK), Slovak, German, French, Spanish, Italian, Croatian and Brazilian Portuguese. First-start selection uses the system locale when supported, with Czech mapped to Slovak and English as the fallback. Some technical names may remain unchanged. Translation information shows catalogue metadata and contributors.

## Appearance and disks
UGSP follows the GNOME light/dark theme automatically. Enable **Show disk details** to reveal technical and system partitions in the storage overview.

## Desktop launcher security
Keep **Automatically allow unverified launchers too** disabled unless you accept the additional risk. It does not override blocked dangerous commands or internet links. **Record UGSP decisions** enables local event logging; use **View log** or **Clear log** to manage the current log. Clearing the current log does not necessarily remove rotated logs. This is not a system-wide activity monitor.

## Cooling diagnostics
Use **Show details** to inspect detected hardware, drivers and sensors, then **Copy** or **Save TXT** if you need to report a problem. Review the information before sharing.

## UGSP APT repository
The panel checks the managed source configuration, public key, package restrictions, installed version and versions in the local APT index. This is a local check, not a live server verification. **Check configuration** refreshes that information.

**Enable repository** and **Disable repository** request system authorisation and confirmation. UGSP refuses unexpected/custom configurations rather than overwriting them. Disabling leaves the application installed but stops updates from that source. Enabling does not refresh the APT index automatically; run `sudo apt update` later or use your normal package manager. Custom configurations must be managed manually by an administrator. See [Updates and Network Diagnostics](https://github.com/Odee1978/ugsp/wiki/Updates-and-Network-Diagnostics).

---

[Back to Wiki Home](https://github.com/Odee1978/ugsp/wiki/Home)
