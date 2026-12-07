
# Lab 10 – Linux System Information

## Objective

To understand and practice Linux system information commands using Ubuntu Linux.

## Commands Covered

- uname – Display system information
- df – Check filesystem disk space
- du – Check directory and file sizes
- free – Check RAM and swap memory
- uptime – Check system running time

## 1. Check System Information (uname)

Display the kernel name:

```bash
uname
```

Display complete system information:

```bash
uname -a
```

Display kernel release:

```bash
uname -r
```

## 2. Check Disk Space (df)

Display disk usage:

```bash
df
```

Display disk usage in human-readable format:

```bash
df -h
```

## 3. Check Directory Size (du)

Display directory disk usage:

```bash
du
```

Display home directory size:

```bash
du -sh ~
```

Display Downloads folder size:

```bash
du -sh ~/Downloads
```

## 4. Check Memory Usage (free)

Display memory usage:

```bash
free
```

Display memory in human-readable format:

```bash
free -h
```

## 5. Check System Uptime

Display system uptime:

```bash
uptime
```

Display uptime in readable format:

```bash
uptime -p
```

Display last system startup time:

```bash
uptime -s
```

## Practical Screenshots

### 1. System Information

![System Information](../screenshots/lab-10-linux-system-information/01-uname-system-info.png)

### 2. Disk Space

![Disk Space](../screenshots/lab-10-linux-system-information/02-disk-space-df.png)

### 3. Directory Size

![Directory Size](../screenshots/lab-10-linux-system-information/03-directory-size-du.png)

### 4. Memory Usage

![Memory Usage](../screenshots/lab-10-linux-system-information/04-memory-usage-free.png)

### 5. System Uptime

![System Uptime](../screenshots/lab-10-linux-system-information/05-system-uptime.png)

## Skills Learned

- Identifying Linux kernel and system information.
- Monitoring filesystem storage.
- Checking directory disk usage.
- Understanding RAM and swap memory.
- Monitoring system uptime and load average.

## Conclusion

Successfully practiced essential Linux system information commands using Ubuntu Linux. These commands are useful for Linux system administration, server monitoring, troubleshooting and cloud support.
