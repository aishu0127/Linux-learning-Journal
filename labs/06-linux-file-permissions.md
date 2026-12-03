
# Lab 06 – Linux File Permissions

## Overview

This lab focuses on understanding and managing Linux file permissions and ownership in Ubuntu Linux.

It covers three important Linux commands: `ls -l`, `chmod`, and `chown`.

These commands help system administrators control file access, manage permissions, and maintain system security.

## Objectives

- Understand Linux file permission structures.
- Identify file owners and groups.
- View file permissions using ls -l.
- Modify permissions using chmod.
- Change file ownership using chown.
- Understand symbolic and numeric permission modes.

## Environment

| Category | Details |
|---|---|
| Operating System | Ubuntu Linux |
| Shell | Bash |
| Terminal | Ubuntu Terminal |
| Difficulty | Beginner |
| Lab Number | 06 |

## Commands Covered

| Command | Description |
|---|---|
| `ls -l` | Display file permissions and ownership |
| `chmod` | Change file and directory permissions |
| `chown` | Change file and directory ownership |

---

## 1. Create a Practice Directory

```bash
mkdir -p ~/lab06-linux-permissions
cd ~/lab06-linux-permissions
```

Verify the directory:

```bash
pwd
ls -la
```

## 2. Create Sample Files

```bash
touch file1.txt
touch file2.txt
touch script.sh
```

Add sample content:

```bash
echo "This is a Linux permissions practice file." > file1.txt

echo "Learning chmod and chown commands." > file2.txt

echo '#!/bin/bash' > script.sh
echo 'echo "Hello from Linux permissions lab"' >> script.sh
```

Verify:

```bash
ls -l
```

## 3. Using the ls -l Command

Display detailed information about files:

```bash
ls -l
```

Example permission structure:

```text
-rw-r--r-- 1 user user 45 file1.txt
```

Permission symbols:

- r = Read
- w = Write
- x = Execute
- - = No permission

The permission groups are:

- Owner: First three permission characters.
- Group: Next three permission characters.
- Others: Last three permission characters.

## 4. Using the chmod Command

The chmod command changes file and directory permissions.

### Symbolic Permissions

Add execute permission to the owner:

```bash
chmod u+x file1.txt
```

Remove execute permission:

```bash
chmod u-x file1.txt
```

Add read permission to the group:

```bash
chmod g+r file1.txt
```

Remove group read permission:

```bash
chmod g-r file1.txt
```

### Numeric Permissions

| Permission | Numeric Value |
|---|---|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

Set read and write permissions for the owner and read-only permissions for group and others:

```bash
chmod 644 file1.txt
```

Give the owner full permissions and group and others read and execute permissions:

```bash
chmod 755 script.sh
```

Give the owner full permissions and remove permissions for group and others:

```bash
chmod 700 file2.txt
```

Verify changes:

```bash
ls -l
```

## 5. Managing Directory Permissions

Create a directory:

```bash
mkdir test-folder
```

Display directory permissions:

```bash
ls -ld test-folder
```

Change directory permissions:

```bash
chmod 755 test-folder
```

Verify:

```bash
ls -ld test-folder
```

## 6. Using the chown Command

The chown command changes the ownership of files and directories.

Check the current username:

```bash
whoami
```

View file ownership:

```bash
ls -l file1.txt
```

Change file ownership to root:

```bash
sudo chown root:root file1.txt
```

Verify the ownership:

```bash
ls -l file1.txt
```

Restore ownership to the current user:

```bash
sudo chown "$USER":"$USER" file1.txt
```

Verify again:

```bash
ls -l file1.txt
```

## 7. Change Directory Ownership

Change directory ownership:

```bash
sudo chown root:root test-folder
```

Verify:

```bash
ls -ld test-folder
```

Restore ownership:

```bash
sudo chown "$USER":"$USER" test-folder
```

Verify:

```bash
ls -ld test-folder
```

## 8. Final Practical Exercise

Execute the following commands:

```bash
cd ~/lab06-linux-permissions

ls -l

chmod 644 file1.txt

chmod 755 script.sh

sudo chown "$USER":"$USER" file1.txt

ls -l

./script.sh
```

Expected output:

```text
Hello from Linux permissions lab
```

---



## Screenshots

The following screenshots demonstrate the practical implementation of Linux file permissions and ownership management using Ubuntu.

### 1. Terminal Setup

Initial Ubuntu terminal setup for the Linux permissions lab.

![Terminal Setup](../screenshots/lab-06-linux-file-permissions/01-terminal-setup.png)

### 2. Create Practice Directory

Creating a practice directory using Linux commands.

![Create Practice Directory](../screenshots/lab-06-linux-file-permissions/02-create-practice-directory.png)

### 3. Create Sample Files

Creating sample files for practicing Linux permissions.

![Create Sample Files](../screenshots/lab-06-linux-file-permissions/03-create-sample-files.png)

### 4. View File Permissions

Using `ls -l` to inspect file permissions and ownership.

![View File Permissions](../screenshots/lab-06-linux-file-permissions/04-ls-permissions.png)

### 5. Symbolic Permissions

Changing file permissions using symbolic notation with `chmod`.

![Symbolic Permissions](../screenshots/lab-06-linux-file-permissions/05-chmod-symbolic.png)

### 6. Numeric Permissions

Managing file permissions using numeric notation with `chmod`.

![Numeric Permissions](../screenshots/lab-06-linux-file-permissions/06-chmod-numeric.png)

### 7. Directory Permissions

Understanding and modifying Linux directory permissions.

![Directory Permissions](../screenshots/lab-06-linux-file-permissions/07-directory-permissions.png)

### 8. Change File Ownership

Using `chown` to change file ownership.

![Change File Ownership](../screenshots/lab-06-linux-file-permissions/08-chown-ownership.png)

### 9. Change Directory Ownership

Changing ownership of Linux directories using `chown`.

![Change Directory Ownership](../screenshots/lab-06-linux-file-permissions/09-chown-directory.png)

### 10. Final Practical Implementation

Final practical demonstration of Linux file permissions and ownership management.

![Final Practical](../screenshots/lab-06-linux-file-permissions/10-final-practical.png)



## Skills Learned

- Linux File Permissions
- File Ownership Management
- Symbolic Permissions
- Numeric Permissions
- Linux Access Control
- Ubuntu Command-Line Administration
- Basic Linux Security

## Conclusion

Successfully completed Lab 06 – Linux File Permissions by practicing ls -l, chmod, and chown commands in Ubuntu Linux.

This lab provided practical experience in managing file permissions and ownership, which are essential skills for Linux administration, IT support, and cybersecurity.

**Lab Status:** Completed

**Difficulty:** Beginner
