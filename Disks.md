# Disks

The storage overview displays detected drives and partitions. It is intended for inspection and safe browsing, not formatting or repartitioning.

## Reading the overview
Drive cards show detected storage type, model and capacity. Depending on the device, UGSP can identify SSDs, SATA disks, USB storage, memory cards and optical media. Select a drive to inspect its partitions, filesystems, mount points and usage. Encrypted and LVM volumes may be shown as nested devices. The current system drive is identified where possible.

Capacity uses decimal units (1 TB = 1000 GB). Filesystem usage is distinct from the physical size of a partition. Reserved/unavailable space may explain why used plus available space does not equal total capacity. Unmounted filesystems may not provide usage information.

## Browse or mount
- **Browse** opens a currently mounted filesystem in the file manager.
- For a supported unmounted data partition, choose the offered read-only mount action and select the partition if prompted. UGSP does not automatically mount unmounted disks.
- **Wake drive** is an explicit action where available. Avoid waking a sleeping drive unnecessarily.
- Use **Refresh** after attaching or removing storage or changing mounts outside UGSP.

A read-only mount prevents ordinary writes through that mount; already mounted filesystems retain their existing mount properties. UGSP does not unlock every encrypted volume or guarantee support for every filesystem.

## Detailed view
Enable **Show disk details** in Settings to include technical and system partitions that are hidden from the simpler view. Do not delete EFI, recovery or other unfamiliar partitions. Use dedicated disk tools only if you understand the consequences and have backups.

---

[Back to Wiki Home](https://github.com/Odee1978/ugsp/wiki/Home)
