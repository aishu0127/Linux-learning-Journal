
# Lab 08 – Linux Package Management

## Overview

This lab covers basic Linux package management using the APT package manager in Ubuntu Linux.

APT (Advanced Package Tool) helps users update package information, install software, and manage installed packages.

## Objectives

- Understand Linux package management.
- Update package information using apt update.
- Install software using apt install.
- List available packages using apt list.
- Verify installed packages.

## Environment

- Operating System: Ubuntu Linux
- Platform: VirtualBox
- Package Manager: APT
- Difficulty: Beginner

## Commands Covered

| Command | Description |
|---|---|
| `sudo apt update` | Refresh package information |
| `sudo apt install tree` | Install the tree package |
| `tree --version` | Verify package installation |
| `apt list` | Display available packages |
| `apt list --installed` | Display installed packages |
| `apt list --upgradable` | Display packages with available upgrades |

## Practical Exercises

### 1. Check Ubuntu Version

```bash
lsb_release -a
```

### 2. Update Package Information

```bash
sudo apt update
```

### 3. Install a Package

```bash
sudo apt install tree
```

### 4. Verify Installation

```bash
tree --version
```

### 5. List Available Packages

```bash
apt list
```

### 6. List Installed Packages

```bash
apt list --installed
```

### 7. Check Available Upgrades

```bash
apt list --upgradable
```

### 8. Create a Practice Directory

```bash
mkdir -p ~/package-management/practice
touch ~/package-management/file1.txt
touch ~/package-management/file2.txt
touch ~/package-management/practice/file3.txt
tree ~/package-management
```

## Practical Screenshots

The following screenshots demonstrate the package management exercises performed in Ubuntu Linux.

### 1. Ubuntu Version

![Ubuntu Version](../screenshots/lab-08-linux-package-management/01-ubuntu-version.png)

### 2. APT Update

![APT Update](../screenshots/lab-08-linux-package-management/02-apt-update.png)

### 3. Install Tree Package

![APT Install](../screenshots/lab-08-linux-package-management/03-apt-install-tree.png)

### 4. Verify Installation

![Verify Installation](../screenshots/lab-08-linux-package-management/04-verify-installation.png)

### 5. List Available Packages

![APT List](../screenshots/lab-08-linux-package-management/05-apt-list.png)

### 6. List Installed Packages

![Installed Packages](../screenshots/lab-08-linux-package-management/06-installed-packages.png)

### 7. Final Practical Exercise

![Final Practical Exercise](../screenshots/lab-08-linux-package-management/07-final-practical-exercise.png)



## Skills Learned

- Linux Package Management
- APT Package Manager
- Software Installation
- Package Information Management
- Ubuntu System Administration

## Conclusion

Successfully practiced basic Linux package management using APT in Ubuntu Linux.

Learned how to update package information, install software, list available packages, and verify installed packages.
