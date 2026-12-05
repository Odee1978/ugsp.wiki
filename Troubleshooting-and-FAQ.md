# Troubleshooting and FAQ

## Why is a feature unavailable?
Check the distribution, desktop environment and hardware requirements. Some features rely on specific Linux drivers, GNOME settings or installed system tools. UGSP intentionally refuses unsupported privileged modifications.

## GPU fan control is unavailable or stops
Return to automatic cooling if possible. Check the detected GPU, driver and sensor information. Do not force manual settings when the hardware is unsupported. If cooling is abnormal, stop demanding workloads and use the driver's normal controls. Export cooling diagnostics for a report.

## Login screen does not change
Check compatibility, image format and size, system authorisation and the final save result. The new image becomes visible on the login screen, not necessarily on the desktop or lock screen. Save work before logging out. Keep the reported backup path if an error occurred.

## A desktop icon will not launch
GNOME may require manual launcher trust. Check UGSP's security result and the installed application's availability. Do not bypass a blocked command or trust an unknown launcher simply to remove a warning.

## Storage information is missing
Refresh after connecting the device. Some usage figures are unavailable until a filesystem is mounted. Some devices or filesystems cannot be inspected or mounted by UGSP. Do not format a drive to make it appear.

## Update check fails
Check the network and retry. A failed GitHub release check is distinct from a failed APT update. The Settings repository panel reads the local APT index only. If enabled, refresh the index with `sudo apt update`. Never turn off signature checks to fix an update error.

## Can I use UGSP without internet?
Local features are designed to work without a network connection. Release checks, software downloads and external payment pages require connectivity.

## Is UGSP open source?
No. The public GitHub repository contains distribution documentation and issue templates. Download the DEB rather than the generated source archives. Third-party licences are included in the installed documentation.

## Reporting a problem
Use [GitHub Issues](https://github.com/Odee1978/ugsp/issues). Include the UGSP version, Ubuntu/GNOME version, relevant hardware, steps to reproduce, expected and actual behaviour, and a screenshot or reviewed diagnostic export when useful. Remove personal data, tokens, private keys and unrelated logs before posting.

---

[Back to Wiki Home](https://github.com/Odee1978/ugsp/wiki/Home)
