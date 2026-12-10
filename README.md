# Disk Management and Mounting

## Objective

Learn how to manage disks, create partitions, format filesystems, and mount additional storage in Linux.

## Steps

### 1. List Disks

List all available disks and partitions.

```bash
lsblk
```

Identify an unused disk. In this exercise, the additional disk is `/dev/sdc` with a capacity of 5.1 GB.

Display detailed disk information:

```bash
sudo fdisk -l /dev/sdc
```

![Screenshot-1](Screenshot-1.png)

### 2. Create a Partition

Use `fdisk` to create a new partition on the available disk (`/dev/sdc`).

```bash
sudo fdisk /dev/sdc
```

Follow these commands inside fdisk:

| Command | Description |
|---|---|
| `n` | Create a new partition |
| `p` | Select primary partition |
| `1` | Select partition number 1 |
| Enter | Accept default first sector |
| Enter | Accept default last sector |
| `p` | Display the partition table |
| `w` | Save changes and exit |

Verify the new partition:

```bash
lsblk
```

The new partition should appear as `/dev/sdc1`.

![Screenshot-2](Screenshot-2.png)

### 3. Format the Partition

Format the new partition using the ext4 filesystem.

```bash
sudo mkfs.ext4 /dev/sdc1
```

Verify the filesystem:

```bash
sudo blkid /dev/sdc1
```

![Screenshot-3](Screenshot-3.png)

### 4. Mount the Partition

Create a mount point and mount the new partition.

```bash
sudo mkdir -p /mnt/mydisk
sudo mount /dev/sdc1 /mnt/mydisk
```

### 5. Verify the Mount

Check whether the partition is mounted correctly.

```bash
df -h
```

Display filesystem and mount point information:

```bash
lsblk -f
```

Expected mount point:

```text
/mnt/mydisk
```

### 6. Add to /etc/fstab

Configure automatic mounting at boot by adding the partition to `/etc/fstab`.

First, retrieve the partition UUID:

```bash
sudo blkid /dev/sdc1
```

UUID obtained:

```text
da8db802-ed43-453c-9fc0-816618f6d0a0
```

Open the filesystem table:

```bash
sudo nano /etc/fstab
```

Add the following entry:

```text
UUID=da8db802-ed43-453c-9fc0-816618f6d0a0 /mnt/mydisk ext4 defaults 0 0
```

Save and exit nano:

- Press `Ctrl + O` to save.
- Press `Enter` to confirm.
- Press `Ctrl + X` to exit.

### 7. Test Automatic Mounting

Test the `/etc/fstab` configuration:

```bash
sudo mount -a
```

If no errors appear, verify the mount:

```bash
df -h
```

### 8. Verify After Reboot

Restart the Ubuntu server:

```bash
sudo reboot
```

After reconnecting, run:

```bash
df -h /mnt/mydisk
```

![Screenshot-4](Screenshot-4.png)

Confirm that `/dev/sdc1` is automatically mounted at `/mnt/mydisk`.

## Final Disk Configuration

| Configuration | Value |
|---|---|
| Disk | `/dev/sdc` |
| Partition | `/dev/sdc1` |
| Capacity | 5.1 GB |
| Filesystem | ext4 |
| Mount point | `/mnt/mydisk` |
| UUID | `da8db802-ed43-453c-9fc0-816618f6d0a0` |
| Automatic mounting | Configured in `/etc/fstab` |

## Useful Linux Commands

| Command | Purpose |
|---|---|
| `lsblk` | List disks and partitions |
| `sudo fdisk -l` | Display disk information |
| `sudo fdisk /dev/sdc` | Create and manage partitions |
| `sudo mkfs.ext4 /dev/sdc1` | Format partition with ext4 |
| `sudo blkid /dev/sdc1` | Display partition UUID |
| `sudo mount /dev/sdc1 /mnt/mydisk` | Mount partition |
| `sudo mount -a` | Test and mount fstab entries |
| `df -h` | Display disk usage |
| `lsblk -f` | Display filesystem information |

## Conclusion

Successfully added and configured an additional 5.1 GB disk on an Ubuntu Server.

The disk was partitioned using `fdisk`, formatted with the ext4 filesystem, mounted at `/mnt/mydisk`, and configured in `/etc/fstab` using its UUID for automatic mounting during system startup.