# Useful Tools

Browse optional utilities by category, search for a tool and filter installed or missing items. The page checks local installation state. It does not automatically install everything in the catalogue.

## Available actions
- **View:** display supported diagnostic output.
- **Launch:** open an installed graphical application or an interactive terminal tool.
- **Install:** select a supported installation method, review the confirmation and authorise it if required. PackageKit may be offered when available; the interactive APT terminal is an alternative.
- **Add to desktop:** create a verified application launcher where supported.

Cancelling authorisation does not grant permission to continue. Third-party tools have their own features, licences and risks. In particular, partition editors can destroy data when used incorrectly.

## Tool catalogue

| Tool | Purpose | Notes |
| --- | --- | --- |
| Fastfetch | Brief overview of the system, CPU, GPU, RAM and environment. | — |
| PCI devices | List of graphics, network and other PCI devices (lspci). | — |
| USB devices | List of connected USB devices (lsusb). | — |
| Temperatures and sensors | Available temperatures, voltages and fans (sensors). | Undetected sensors are not configured automatically. |
| Htop | Interactive processes, CPU and memory usage. | Opens a separate terminal. |
| Resources | Graphical monitoring of processes and system resources. | — |
| System logs | View the system journal in GNOME Logs. | — |
| GNOME Disks | Disks, partitions and health information. | This application can also modify disks. UGSP does not change anything automatically. |
| Partitions and mounts (lsblk) | Overview of physical disks, partitions, formats and mount points. | Read-only; util-linux is usually part of the base installation. |
| Disk Usage Analyzer | Graphical analysis of disk space usage. | — |
| SMART diagnostics | Disk health and diagnostic data (smartctl). | Some SMART data requires administrator privileges. We do not run tests or write data. |
| NVMe diagnostics | List of NVMe drives and controllers. | Some NVMe information may be unavailable without privileges. |
| GParted | Advanced partition management. | Warning: GParted can modify and delete partitions. Only launch it if you know what you are doing. |
| Vulkan diagnostics | Information about the Vulkan driver and available GPUs. | — |
| Vulkan cube | Graphical Vulkan acceleration test window (vkcube). | The test opens a graphical window and may slightly load the GPU. |
| OpenGL diagnostics | OpenGL acceleration information (glxinfo -B); mainly useful for troubleshooting. | Optional. Not required for normal Ubuntu use. |
| Curl | Version and supported protocols of curl (without internet access). | Displaying the version alone sends no network requests. |
| Remmina | Graphical connection to remote computers. | — |
| Evolution | GNOME graphical mail, calendar, contacts and tasks. | Not a required part of the system. May require account setup. |
| Bazaar | Graphical Flatpak and Flathub application centre. Complements Ubuntu App Center. | APT also installs the required Flatpak. Confirm adding Flathub separately if needed; UGSP does not modify repositories automatically. |
| Machinectl / systemd-container | Advanced system container management tools; only displays the machinectl version. | Not required for normal Ubuntu use or our login screen customisation. |

---

[Back to Wiki Home](https://github.com/Odee1978/ugsp/wiki/Home)
