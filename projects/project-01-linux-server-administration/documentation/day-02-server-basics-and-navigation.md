# Day 02 – Server Basics and Navigation

## 1. Objective

Explore the Ubuntu Server environment and understand the Linux directory structure, basic terminal commands, system information and network configuration.

## 2. Environment

- Host OS: macOS
- Virtualization: UTM
- Guest OS: Ubuntu Server ARM64
- Shell: Bash
- Project: Linux Server Administration

## 3. Topics Covered

- Linux directory structure
- Navigating directories using terminal commands
- Checking the current working directory
- Listing files and directories
- Viewing system information
- Identifying IP addresses and network interfaces
- Understanding disk and memory usage

## 4. Practical Tasks

### Task 1 – Check the current user

```bash
whoami
```

Purpose: Displays the username of the currently logged-in user.

### Task 2 – Check the server hostname

```bash
hostname
```

Purpose: Displays the hostname assigned to the Ubuntu Server.

### Task 3 – Display the current directory

```bash
pwd
```

Purpose: Shows the present working directory.

### Task 4 – List files and directories

```bash
ls
ls -l
ls -la
```

Purpose:
- `ls` displays directory contents.
- `ls -l` displays detailed file information.
- `ls -la` also displays hidden files.

### Task 5 – Navigate through directories

```bash
cd /
cd /home
cd ~
cd ..
```

Purpose:
- `cd /` moves to the root directory.
- `cd /home` opens the home directory location.
- `cd ~` moves to the current user's home directory.
- `cd ..` moves one directory level up.

### Task 6 – Check operating system information

```bash
cat /etc/os-release
```

Purpose: Displays the Ubuntu operating system details and version.

### Task 7 – Check kernel information

```bash
uname -a
```

Purpose: Displays kernel and system architecture information.

### Task 8 – Check network interfaces and IP addresses

```bash
ip addr
```

Purpose: Displays network interfaces and their assigned IP addresses.

### Task 9 – Check disk usage

```bash
df -h
```

Purpose: Displays filesystem disk usage in a human-readable format.

### Task 10 – Check memory usage

```bash
free -h
```

Purpose: Displays RAM and swap memory usage.

## 5. Commands Reference

| Command | Purpose |
|---|---|
| whoami | Display current username |
| hostname | Display server hostname |
| pwd | Display current directory |
| ls | List directory contents |
| ls -l | Show detailed file information |
| ls -la | Show hidden and normal files |
| cd | Change directory |
| cat /etc/os-release | Display OS information |
| uname -a | Display kernel information |
| ip addr | Display network interfaces |
| df -h | Check disk usage |
| free -h | Check memory usage |

## 6. Screenshots and Evidence

The following screenshots demonstrate the Linux server basics and navigation practical exercises completed during Day 02.

### 1. User and Hostname

![User and Hostname](../screenshots/day-02-server-basics/01-user-and-hostname.png)

Commands practiced: `whoami`, `hostname`.

### 2. Linux Directory Navigation

![Linux Directory Navigation](../screenshots/day-02-server-basics/02-linux-directory-navigation.png)

Commands practiced: `pwd`, `ls`, `ls -l`, `ls -la`, `cd`.

### 3. Ubuntu System Information

![Ubuntu System Information](../screenshots/day-02-server-basics/03-ubuntu-system-information.png)

Commands practiced: `cat /etc/os-release`, `uname -a`.

### 4. Network IP Address

![Network IP Address](../screenshots/day-02-server-basics/04-network-ip-address.png)

Commands practiced: `ip addr`, `ip route`.

### 5. Disk Usage

![Disk Usage](../screenshots/day-02-server-basics/05-disk-usage.png)

Command practiced: `df -h`.

### 6. Memory Usage

![Memory Usage](../screenshots/day-02-server-basics/06-memory-usage.png)

Command practiced: `free -h`.
## 7. What I Learned

1. Understood the Linux directory structure.
2. Practised navigating directories using the terminal.
3. Learned how to check the current user and hostname.
4. Explored Ubuntu operating system and kernel information.
5. Learned how to identify network interfaces and IP addresses.
6. Practised checking disk and memory usage.

## 8. Challenges Encountered

Record any errors or difficulties experienced while navigating directories or checking system information.

## 9. Completion Status

**Status:** In Progress

Update this section after completing the practical exercises and verifying the commands.

## 10. Conclusion

This practical introduced essential Linux server navigation and system information commands. These skills are important for understanding, monitoring and administering a Linux server.
