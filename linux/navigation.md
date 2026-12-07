# Navigation

---

## Current Directory

The shell keeps track of a **current working directory**. Commands that use relative paths read from and write to this directory.

---

### `pwd`

`pwd` prints the absolute path to the current working directory.

```bash
pwd
```

For example:

```text
/home/andy/projects
```

### `ls`

`ls` lists files and directories.

```bash
ls
ls -l
ls -a
ls -lah
```

- `ls` displays visible entries in the current directory.
- `ls -l` uses a detailed, long format.
- `ls -a` includes hidden entries whose names begin with `.`.
- `ls -lah` combines detailed listing, hidden entries, and human-readable sizes.

List a specific directory without changing the current directory:

```bash
ls /usr/bin
ls projects
```

### `cd`

`cd` changes the current working directory.

```bash
cd /usr/bin
cd projects
cd ..
cd ~
cd
```

- `cd projects` enters the `projects` directory below the current directory.
- `cd ..` moves to the parent directory.
- `cd ~` or `cd` moves to the home directory.
- `cd /` moves to the root directory.

Move to the previous directory:

```bash
cd -
```

---

## Absolute and Relative Paths

### Absolute Paths

An absolute path starts at the filesystem root `/` and gives a complete location.

```bash
cd /home/andy/projects
ls /usr/bin
cat /etc/hostname
```

Absolute paths work the same way regardless of the current directory.

### Relative Paths

A relative path starts from the current working directory.

```bash
cd projects
cd ../documents
ls images
```

- `.` means the current directory.
- `..` means the parent directory.
- `~` means the current user's home directory.
- `~username` means another user's home directory, when available.

---

## Root and Home Directories

### Root Directory

The root directory is `/`, the top of the Linux filesystem hierarchy.

```bash
cd /
ls
```

It contains the main system directories. Every absolute path begins at `/`.

### Home Directory

The home directory is a user's personal storage location. It is commonly `/home/username` on Linux.

```bash
echo ~
cd ~
cd
```

The root user commonly has `/root` as its home directory.

---

## Common System Directories

| Directory | Purpose |
| --- | --- |
| `/bin` | Essential user commands |
| `/sbin` | Essential system and administration commands |
| `/usr` | User applications, libraries, documentation, and utilities |
| `/etc` | System-wide configuration files |
| `/var` | Variable data such as logs, caches, and application data |
| `/tmp` | Temporary files |
| `/home` | User home directories |
| `/root` | Root user's home directory |
| `/dev` | Device files |
| `/proc` | Runtime process and kernel information |
| `/sys` | Kernel and hardware information |
| `/mnt` | Temporarily mounted filesystems |
| `/media` | Removable media mount points |
| `/opt` | Optional or third-party software |

Directory layouts can vary slightly among Linux distributions.