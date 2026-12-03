# Lab 07 – Linux User and Group Management

## Overview

This lab focuses on understanding Linux user identification, group membership, and administrative privileges. It demonstrates how to identify the currently logged-in user, inspect user and group information, and understand the use of sudo.

## Objectives

- Identify the currently logged-in Linux user.
- Understand User ID (UID) and Group ID (GID).
- Display user group memberships.
- Understand administrative privileges using sudo.
- Inspect sudo permissions.

## Commands Used

| Command | Description |
|---|---|
| `whoami` | Displays the current username |
| `id` | Displays UID, GID, and group information |
| `groups` | Displays group memberships |
| `sudo whoami` | Executes whoami with elevated privileges |
| `sudo -l` | Lists available sudo permissions |

## Practical Implementation

### 1. Identify the Current User

```bash
whoami
```

Displays the username of the currently logged-in user.

### 2. Display User and Group IDs

```bash
id
```

Displays the UID, primary GID, and supplementary groups associated with the user.

### 3. Display Group Membership

```bash
groups
```

Displays the groups associated with the current user.

### 4. Execute a Command with Elevated Privileges

```bash
sudo whoami
```

Executes the command with administrative privileges and displays `root` when successful.

### 5. Check Sudo Permissions

```bash
sudo -l
```

Displays the commands that the current user is permitted to execute using sudo.

## Screenshots

1. `lab-07-whoami.png` – Current user identification.
2. `lab-07-id-command.png` – User ID and group information.
3. `lab-07-groups-command.png` – Group membership.
4. `lab-07-sudo-whoami.png` – Administrative privilege demonstration.
5. `lab-07-sudo-permissions.png` – Sudo permissions.

## Key Learnings

- Learned how to identify Linux users.
- Understood UID and GID.
- Learned how to inspect group memberships.
- Understood the purpose of sudo.
- Learned how to check administrative permissions.

## Conclusion

This lab provided practical experience with Linux user identification, group information, and administrative privileges. These concepts are essential for Linux system administration, server management, and cybersecurity.

**Difficulty Level:** Beginner

**Category:** Linux System Administration

**Status:** Completed
