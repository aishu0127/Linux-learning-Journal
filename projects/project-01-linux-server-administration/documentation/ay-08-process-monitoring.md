
# Day 08 – Process Monitoring

## Objective

The objective of this practical was to understand Linux process monitoring and learn how to identify, monitor, search and terminate running processes using commands such as ps, top, pgrep and kill.

## Environment

- Operating System: Ubuntu Server
- Virtualization: UTM
- Project: Linux Server Administration
- Lab: Day 08 – Process Monitoring

## Linux Process Monitoring Commands

### 1. ps Command

The ps command displays information about currently running processes.

Command used:

```bash
ps
ps aux
```

The ps aux command displays detailed information about processes, including their PID, CPU usage, memory usage and process status.

### 2. top Command

The top command provides real-time information about running processes and system resource utilisation.

Command used:

```bash
top
```

Useful keyboard shortcuts:

- P – Sort by CPU usage.
- M – Sort by memory usage.
- T – Sort by running time.
- q – Exit the top interface.

### 3. pgrep Command

The pgrep command searches for processes based on their names and displays their process IDs.

Commands used:

```bash
pgrep -a bash
pgrep -a sshd
pgrep -l bash
```

### 4. kill Command

The kill command sends signals to processes. It is commonly used to request termination of a running process.

A test background process was created using:

```bash
sleep 300 &
```

The process ID was identified using:

```bash
echo $!
```

The process was checked using:

```bash
ps -p PID
```

The process was terminated using:

```bash
kill PID
```

### 5. Process Verification

After terminating the process, its status was verified using:

```bash
ps -p PID
```

The process no longer appeared in the output, confirming successful termination.

## Screenshots

### Screenshot 01 – ps Command
![ps command](../screenshots/day-08-process-monitoring/01-ps-command.png)

### Screenshot 02 – top Command
![top command](../screenshots/day-08-process-monitoring/02-top-command.png)

### Screenshot 03 – pgrep Command
![pgrep command](../screenshots/day-08-process-monitoring/03-pgrep-command.png)

### Screenshot 04 – kill Command
![kill command](../screenshots/day-08-process-monitoring/04-kill-command.png)

### Screenshot 05 – Process Verification
![process verification](../screenshots/day-08-process-monitoring/05-process-verification.png)

## Key Learnings

- Learned how to display running processes using ps.
- Understood real-time system monitoring using top.
- Learned how to identify process IDs using pgrep.
- Practised terminating processes using kill.
- Understood how to verify whether a process has stopped.
- Gained practical experience with Linux process management.

## Conclusion

This practical helped me understand Linux process monitoring and management. I learned how Linux administrators monitor running processes, identify resource-intensive applications and safely terminate unnecessary processes.
