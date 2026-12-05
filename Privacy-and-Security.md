# Privacy and Security

## Local operation and network access
UGSP has no application telemetry feature. The interface and bundled payment QR images are local. Release checks contact GitHub; network diagnostics may probe the default gateway and external hosts. Optional software installation uses system package services and their configured repositories. Payment pages open only when requested. Those external services may process ordinary connection information under their own policies.

Settings, cached update results and launcher decisions are stored locally. Diagnostics are exported when requested and should be reviewed before sharing. UGSP does not monitor ordinary desktop launcher clicks outside the application.

## Privileged operations
The normal GUI runs without administrator privileges. Supported sensitive operations use the installed system binary and PolicyKit authorisation. Do not run the whole GUI as root. The cooling watchdog is designed to restore driver control if its helper exits; it does not replace hardware safeguards. The login-screen workflow validates images and backs up configuration. The disk browser requests read-only mounts for supported unmounted data partitions.

## Updates and trust
The official APT source uses a dedicated public signing key and package restrictions. APT validates signed repository metadata and package hashes. The local DEB is accompanied by SHA256SUMS for integrity checking; a hash alone is not a publisher signature. Obtain the installer from the official release page.

## Licence and source code
UGSP is proprietary, free-to-use software for personal, educational and commercial use under the bundled licence. Donations are voluntary. Third-party components retain their own licences and rights. The GitHub-generated source archives in the public distribution repository contain documentation and issue templates, not the proprietary application source.

Installed documentation is located at `/usr/share/doc/ubuntu-gnome-starter-pack/`, including LICENSE, PRIVACY.md, copyright, THIRD-PARTY-NOTICES.txt and VENDORING.md. These documents describe the actual release terms and take precedence over this summary.

UGSP is independent and is not affiliated with or endorsed by Canonical. No software can guarantee complete security; report suspected vulnerabilities without posting secrets or exploit details publicly.

---

[Back to Wiki Home](https://github.com/Odee1978/ugsp/wiki/Home)
