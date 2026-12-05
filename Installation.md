# Installation

## Requirements
UGSP 0.6.0 targets Ubuntu 26.04 LTS with GNOME on amd64 (64-bit Intel or AMD). It is distributed as a Debian package, not a Snap or AppImage. The package requires curl, GTK 3 and WebKitGTK 4.1; APT resolves these dependencies. Hardware-specific features may not be available on every computer. Other distributions and desktop environments are not guaranteed to work.

## Download and install
1. Open the [official release](https://github.com/Odee1978/ugsp/releases/tag/v0.6.0).
2. Download `ubuntu-gnome-starter-pack_0.6.0_amd64.deb` and optionally `SHA256SUMS` into the same folder. The automatically generated source archives are not installers.
3. To verify the download, open a terminal in that folder and run `sha256sum -c SHA256SUMS`. The package should report OK.
4. Open the DEB with a compatible package installer, or run:

```sh
sudo apt install ./ubuntu-gnome-starter-pack_0.6.0_amd64.deb
```

5. Open Ubuntu GNOME Starter Pack from the application menu. Do not start the GUI with sudo.

## Updates and repository configuration
Installing the official DEB also configures the signed UGSP APT repository, its public key and package restrictions. It does not run `apt update` automatically during installation. APT can install future versions through normal package management:

```sh
sudo apt update
sudo apt install ubuntu-gnome-starter-pack
```

See [Settings](https://github.com/Odee1978/ugsp/wiki/Settings) and [Updates and Network Diagnostics](https://github.com/Odee1978/ugsp/wiki/Updates-and-Network-Diagnostics) to manage repository access. Disabling the repository does not uninstall UGSP.

## Uninstalling
`sudo apt remove ubuntu-gnome-starter-pack` removes the application but retains its managed APT configuration. To remove the package and its managed configuration files, use `sudo apt purge ubuntu-gnome-starter-pack`. Personal application data and desktop or system changes made previously are not necessarily removed. Restore automatic GPU fan control before uninstalling. Do not delete unrelated APT sources or system files.

## Installation issues
If the installer cannot resolve dependencies, check your Ubuntu version and normal Ubuntu repositories. A local file access warning involving `_apt` may occur when the package is in a restricted home folder; check whether installation actually completed. See [Troubleshooting and FAQ](https://github.com/Odee1978/ugsp/wiki/Troubleshooting-and-FAQ).

---

[Back to Wiki Home](https://github.com/Odee1978/ugsp/wiki/Home)
