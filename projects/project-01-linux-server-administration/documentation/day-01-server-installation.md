# Day 01 – Ubuntu Server Installation

## 1. Objective

Set up an Ubuntu Server ARM64 virtual machine using UTM on macOS and understand the initial server installation process.

## 2. Environment

- Host operating system: macOS
- Virtualization software: UTM
- Guest operating system: Ubuntu Server ARM64
- Installation image: Ubuntu Server ARM64 ISO

## 3. Tasks Attempted

- Created a virtual machine in UTM.
- Attached the Ubuntu Server ARM64 ISO.
- Configured virtual machine storage.
- Started the virtual machine.
- Reached the Ubuntu Server GRUB boot menu.
- Started the Ubuntu Server installation.
- Encountered an installation error during the installation process.

## 4. Troubleshooting

### Issue 1 – QEMU virtual disk error

**Error observed:**

`Bus 'ide.0' not found`

**Observation:**

UTM reported an error while starting QEMU because the configured virtual disk referenced a device bus that could not be found.

**Next step:**

Review the virtual machine's drive configuration and ensure the virtual disk is attached using a supported interface.

### Issue 2 – Ubuntu Server installation error

**Error observed:**

`Sorry, there was a problem completing the installation.`

**Observation:**

The Ubuntu installer started, but the installation did not complete successfully.

**Next step:**

Inspect the installer report and logs, correct the underlying issue, and retry the installation.

## 5. Screenshots and Evidence

### 1. UTM Virtual Machine Configuration

![UTM VM Configuration](../screenshots/day-01-server-installation/01-utm-vm-configuration.png)

This screenshot shows the Ubuntu Server virtual machine configuration in UTM.

### 2. Ubuntu Server Installer

![Ubuntu Server Installer](../screenshots/day-01-server-installation/02-ubuntu-server-installer.png)

This screenshot shows the Ubuntu Server ARM64 installer.

### 3. Ubuntu Server Installation Complete

![Ubuntu Server Installation Complete](../screenshots/day-01-server-installation/03-ubuntu-server-installation-complete.png)

This screenshot documents the completed Ubuntu Server installation.

### 4. Server Login and System Information

![Server Login and System Information](../screenshots/day-01-server-installation/04-server-login-and-system-information.png)

This screenshot shows the server login and system information.

### 5. SSH Service Status

![SSH Service Status](../screenshots/day-01-server-installation/05-ssh-service-status.png)

This screenshot shows the SSH service status.

## 6. Learning Outcomes

- Understood the role of a virtual machine.
- Learned how to attach an Ubuntu Server ARM64 ISO in UTM.
- Observed the Ubuntu GRUB boot menu.
- Identified that virtual disk configuration can affect VM startup.
- Learned to record installation errors for troubleshooting.

## 7. Completion Status

**Status: In Progress**

Ubuntu Server installation is not yet confirmed as successful. I will update this documentation after resolving the installation error and verifying that I can log in to the server.
