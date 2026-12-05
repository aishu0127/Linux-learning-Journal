# Lab 09 – Linux Process Management

## Introduction

Linux process management is the process of viewing, monitoring, searching, and controlling running processes in a Linux operating system.

A process is an instance of a running program. Every process is assigned a unique Process ID (PID).

In this lab, I practiced essential Linux process management commands using Ubuntu Linux.

## Learning Objectives

- Understand Linux processes and Process IDs (PID).
- View running processes using `ps`.
- Monitor processes in real time using `top`.
- Search for processes using `pgrep`.
- Terminate processes using `kill`.

## 1. Understanding Linux Processes

A process is a program that is currently running on the system.

Each process has:
- Process ID (PID)
- Process name
- User who owns the process
- CPU and memory usage
- Process status

**Command:**

```bash
ps
```

This command displays processes running in the current terminal session.

## 2. View Running Processes Using ps

The `ps` command displays information about active processes.

**Command:**

```bash
ps
```

To display all running processes with detailed information:

```bash
ps aux
```

To display processes in full-format listing:

```bash
ps -ef
```

**What I learned:**
- How to view running processes.
- How to identify process IDs.
- How to check process owners and resource information.

## 3. Monitor Processes Using top

The `top` command displays real-time information about running processes and system resource usage.

**Command:**

```bash
top
```

It displays:
- CPU usage
- Memory usage
- Running processes
- Process IDs
- System load information

**Useful key:**

Press `q` to exit the top interface.

## 4. Search Processes Using pgrep

The `pgrep` command searches for processes by name and displays their Process IDs.

**Command:**

```bash
pgrep bash
```

To display the process ID along with the process name:

```bash
pgrep -a bash
```

**What I learned:**
- How to search for a running process.
- How to identify the PID of a specific process.

## 5. Terminate Processes Using kill

The `kill` command sends a signal to a process using its Process ID.

First, start a harmless test process:

```bash
sleep 300 &
```

Find its process ID:

```bash
pgrep -a sleep
```

Terminate the test process using its PID:

```bash
kill PID
```

Replace `PID` with the actual process ID displayed by the previous command.

You can also explicitly send the termination signal:

```bash
kill -15 PID
```

Verify that the process has stopped:

```bash
pgrep -a sleep
```

If the test process has terminated, it should no longer appear.

**Important:** Only terminate processes you own or are authorized to manage. Avoid killing essential system processes.

## 6. Practical Exercise

Perform the following commands in Ubuntu Linux:

```bash
# Display running processes
ps

# Display all processes
ps aux

# Monitor processes
top

# Search for bash processes
pgrep -a bash

# Start a test process
sleep 300 &

# Find the test process
pgrep -a sleep

# Terminate the test process
kill PID

# Verify termination
pgrep -a sleep
```

Remember to replace `PID` with the actual process ID.

## Practical Screenshots

The following screenshots demonstrate the Linux process management exercises performed in Ubuntu Linux.

### 1. View Running Processes

![PS Command](../screenshots/lab-09-linux-process-management/01-ps-command.png)

### 2. View All Processes

![PS AUX Command](../screenshots/lab-09-linux-process-management/02-ps-aux.png)

### 3. Monitor Processes

![TOP Command](../screenshots/lab-09-linux-process-management/03-top-command.png)

### 4. Search Processes

![PGREP Command](../screenshots/lab-09-linux-process-management/04-pgrep-command.png)

### 5. Start a Test Process

![Sleep Process](../screenshots/lab-09-linux-process-management/05-sleep-process.png)

### 6. Terminate a Process

![Kill Command](../screenshots/lab-09-linux-process-management/06-kill-command.png)

### 7. Verify Process Termination

![Process Verification](../screenshots/lab-09-linux-process-management/07-process-verification.png)

## Skills Learned

- Linux process management fundamentals.
- Viewing and monitoring running processes.
- Identifying Process IDs (PID).
- Searching processes using `pgrep`.
- Managing and terminating processes using `kill`.
- Basic Ubuntu system administration.

## Conclusion

In this lab, I learned how to manage Linux processes using `ps`, `top`, `pgrep`, and `kill`. I practiced identifying running processes, monitoring system activity, searching for specific processes, and safely terminating a test process.

These skills are essential for Linux system administration, troubleshooting, and server management.
