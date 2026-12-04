
# Lab 05 – Linux File Searching

## Overview

This lab focuses on searching files, directories, and text patterns in Ubuntu Linux using the `find`, `grep`, and `which` commands.

These commands are useful for Linux system administration, troubleshooting, and cybersecurity operations.

## Objectives

- Understand how to search for files and directories.
- Learn how to locate files using different search conditions.
- Search for specific words and patterns inside files.
- Identify the location of executable commands.
- Improve Linux command-line skills.

## Environment

| Category | Details |
|---|---|
| Operating System | Ubuntu Linux |
| Shell | Bash |
| Terminal | Ubuntu Terminal |
| Difficulty | Beginner |
| Lab Number | 05 |

## Commands Covered

| Command | Description |
|---|---|
| `find` | Search for files and directories |
| `grep` | Search for text and patterns inside files |
| `which` | Locate executable command paths |

---

## 1. Create a Practice Directory

Create a directory for practicing file searching commands.

```bash
mkdir -p ~/lab05-file-searching
cd ~/lab05-file-searching
```

Verify the current directory:

```bash
pwd
ls -la
```

## 2. Create Sample Files

Create four text files for practical exercises.

```bash
touch notes.txt
touch linux.txt
touch cybersecurity.txt
touch commands.txt
```

Add sample content:

```bash
echo "Linux is an open-source operating system." > linux.txt

echo "Cybersecurity protects systems and networks." > cybersecurity.txt

echo "Linux commands help administrators manage servers." > commands.txt

echo "Learning Linux file searching." > notes.txt
```

Verify the created files:

```bash
ls -l
```

## 3. Using the find Command

The `find` command searches for files and directories based on specified conditions.

### Find a specific file

```bash
find . -name "linux.txt"
```

### Find all text files

```bash
find . -name "*.txt"
```

### Find directories

```bash
find . -type d
```

### Find files only

```bash
find . -type f
```

### Perform a case-insensitive filename search

```bash
find . -iname "LINUX.TXT"
```

## 4. Using the grep Command

The `grep` command searches for specific text or patterns inside files.

### Search for a specific word

```bash
grep "Linux" linux.txt
```

### Perform a case-insensitive search

```bash
grep -i "linux" linux.txt
```

### Search across multiple files

```bash
grep "Linux" *.txt
```

### Display matching line numbers

```bash
grep -n "Linux" *.txt
```

### Search recursively inside a directory

```bash
grep -r "Linux" .
```

### Count matching lines

```bash
grep -c "Linux" linux.txt
```

## 5. Using the which Command

The `which` command identifies the executable path of a command.

### Locate the ls command

```bash
which ls
```

### Locate the grep command

```bash
which grep
```

### Locate the find command

```bash
which find
```

### Locate Python 3

```bash
which python3
```

Note: The returned paths may vary depending on the Ubuntu installation.

## 6. Final Practical Exercise

Execute the following commands to practice all three file searching utilities.

```bash
cd ~/lab05-file-searching

find . -name "*.txt"

grep -n "Linux" *.txt

which grep
```

Observe the terminal output and verify that each command performs its expected function.

---



## Practical Screenshots

The following screenshots demonstrate the exercises performed in Ubuntu Linux.

### 1. Terminal Setup

![Terminal Setup](../screenshots/lab-05-linux-file-searching/01-terminal-setup.png)

### 2. Creating Sample Files

![Create Files](../screenshots/lab-05-linux-file-searching/02-create-files.png)


### 3. Find Command

![Find Command](../screenshots/lab-05-linux-file-searching/03-find-command.png)


### 4. Find File Types

![Find File Types](../screenshots/lab-05-linux-file-searching/04-find-file-type.png)

### 5. Grep Options

![Grep Options](../screenshots/lab-05-linux-file-searching/05-grep-options.png)

### 6. Which Command

![Which Command](../screenshots/lab-05-linux-file-searching/06-which-command.png)

### 7. Final Practical Exercise

![Final Exercise](../screenshots/lab-05-linux-file-searching/07-final-practical.png)

## Skills Learned

- Linux File Searching
- Directory Searching
- Text Pattern Searching
- Command-Line Operations
- Executable Path Identification
- Basic Linux Administration
- Ubuntu Terminal Usage

## Conclusion

Successfully completed Lab 05 – Linux File Searching by practicing the `find`, `grep`, and `which` commands in Ubuntu Linux.

This lab improved practical knowledge of Linux file management, text searching, and command-line utilities.

**Lab Status:** Completed

**Difficulty Level:** Beginner
