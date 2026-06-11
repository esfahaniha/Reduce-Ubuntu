# Reduce Ubuntu LVM Disk Size and Migrate to a Smaller Virtual Disk

## Overview

This guide explains how to reduce the size of an Ubuntu LVM-based disk and then migrate the system to a smaller virtual disk using GParted and VMware vCenter Converter.

**Warning:** Always create a backup or VM snapshot before modifying partitions, logical volumes, or filesystems. Any mistake can result in data loss.

---

# Current Layout Example

Initial disk size:

```
/dev/sda = 100GB
└── /dev/sda3
    └── ubuntu-vg
        └── ubuntu-lv
```

Target size:

```
30GB
```

---

# Step 1 - Boot into Rescue Mode

The root filesystem cannot be reduced while mounted.

Boot the server using:

* Ubuntu Live ISO
* GParted Live ISO
* Rescue Environment

Open a terminal after booting.

---

# Step 2 - Activate LVM

Scan and activate the volume group:

```bash
sudo vgscan
sudo vgchange -ay
```

Verify the logical volumes:

```bash
sudo lvdisplay
```

Example output:

```bash
/dev/ubuntu-vg/ubuntu-lv
```

---

# Step 3 - Check Filesystem Integrity

Before shrinking, run a filesystem check:

```bash
sudo e2fsck -f /dev/ubuntu-vg/ubuntu-lv
```

Wait until the check completes successfully.

---

# Step 4 - Shrink the Filesystem

Reduce the filesystem size to the desired value.

Example:

```bash
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv 30G
```

Important:

* Wait for the operation to finish completely.
* Do not interrupt the process.
* Ensure the target size is larger than the actual data stored.

Verify:

```bash
sudo resize2fs -P /dev/ubuntu-vg/ubuntu-lv
```

---

# Step 5 - Reduce the Logical Volume

After shrinking the filesystem:

```bash
sudo lvreduce -L 30G /dev/ubuntu-vg/ubuntu-lv
```

Confirm when prompted.

Verify:

```bash
sudo lvdisplay
```

---

# Step 6 - Reduce the Physical Volume

Shrink the LVM physical volume:

```bash
sudo pvresize --setphysicalvolumesize 30G /dev/sda3
```

Verify:

```bash
sudo pvdisplay
```

---

# Step 7 - Shrink the Partition Using GParted

Boot using GParted Live.

Open GParted and locate:

```
/dev/sda3
```

Resize the partition so that it matches the new PV size.

Example:

```
Old Size: 100GB
New Size: 30GB
```

Apply changes and wait for completion.

---

# Step 8 - Create a New Smaller Virtual Disk

In VMware:

1. Create a new VM.
2. Create a virtual disk matching the desired size.
3. Example:

```
30GB
```

Do not start installation.

---

# Step 9 - Migrate Using VMware vCenter Converter

Open VMware vCenter Converter.

Select:

```
Source:
Powered-on Machine
```

or

```
Source:
Existing VM
```

For Destination:

```
VMware Infrastructure Virtual Machine
```

During conversion:

* Select only required partitions.
* Copy the resized partitions.
* Exclude unused space.

The converter will clone the system into the new smaller virtual disk.

---

# Step 10 - Verify Boot

Power on the newly converted VM.

Verify:

```bash
lsblk
```

```bash
df -h
```

```bash
pvs
vgs
lvs
```

Confirm:

* System boots correctly.
* Filesystem is healthy.
* LVM sizes are correct.
* Applications are working normally.

---

# Example Verification

```bash
lsblk
```

Expected:

```text
sda      30G
└─sda3
  └─ubuntu--vg-ubuntu--lv
```

```bash
df -h
```

Expected:

```text
Filesystem                        Size  Used Avail Use%
/dev/mapper/ubuntu--vg-ubuntu--lv 30G   XXG   XXG
```

---

# Troubleshooting

## Filesystem Larger Than LV

If you receive errors during lvreduce:

```bash
e2fsck -f /dev/ubuntu-vg/ubuntu-lv
resize2fs /dev/ubuntu-vg/ubuntu-lv 30G
```

Then retry:

```bash
lvreduce -L 30G /dev/ubuntu-vg/ubuntu-lv
```

---

## PV Resize Fails

Check used extents:

```bash
pvs
pvdisplay -m
```

Data may still exist near the end of the PV.

---

## VM Does Not Boot

Boot using Ubuntu ISO and reinstall GRUB:

```bash
sudo mount /dev/ubuntu-vg/ubuntu-lv /mnt
sudo grub-install --root-directory=/mnt /dev/sda
sudo update-grub
```

---

# Best Practice

Always perform operations in this order:

```text
1. e2fsck
2. resize2fs
3. lvreduce
4. pvresize
5. resize partition (GParted)
6. VMware Converter migration
```

Never reduce an LVM volume before reducing the filesystem stored inside it.
