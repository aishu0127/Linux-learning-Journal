# Lab 12: Linux Text Processing

## Overview
This lab covers essential Linux text-processing commands used to search, sort, count, and extract information from text files.

## Objectives
- Understand Linux text-processing commands.
- Search text using `grep`.
- Sort data using `sort`.
- Identify duplicate lines using `uniq`.
- Count lines, words, and characters using `wc`.
- Extract fields using `cut`.

## Commands Covered

| Command | Purpose |
|---|---|
| `grep` | Search for text patterns |
| `sort` | Sort lines alphabetically or numerically |
| `uniq` | Identify or remove consecutive duplicates |
| `wc` | Count lines, words, bytes, and characters |
| `cut` | Extract specific fields or characters |

## Practical Exercises

### 1. grep
```bash
grep "Aishwarya" students.txt
grep -i "rahul" students.txt
grep -n "Priya" students.txt
```

### 2. sort
```bash
sort students.txt
sort -r students.txt
sort -n numbers.txt
```

### 3. uniq
```bash
uniq students.txt
sort students.txt | uniq
sort students.txt | uniq -c
sort students.txt | uniq -d
```

### 4. wc
```bash
wc students.txt
wc -l students.txt
wc -w students.txt
wc -c students.txt
wc -m students.txt
```

### 5. cut
```bash
cut -d ',' -f 1 employees.csv
cut -d ',' -f 2 employees.csv
cut -d ',' -f 3 employees.csv
cut -d ',' -f 1,3 employees.csv
cut -c 1-5 students.txt
```

## Mini Project: Log File Analysis

Created a sample access log and performed:
- Error searching using `grep`.
- Error counting using `wc`.
- Duplicate identification using `sort` and `uniq`.
- Total line counting using `wc`.

## Key Learnings
- Searching for specific information in files.
- Sorting and filtering text.
- Identifying duplicate entries.
- Extracting useful information from CSV files.
- Combining Linux commands using pipes.

## Screenshots

### 1. grep Command
Searching for specific words and patterns in text files.

![grep command](../screenshots/lab-12-linux-text-processing/01-grep-command.png)

### 2. sort Command
Arranging text alphabetically and numerically.

![sort command](../screenshots/lab-12-linux-text-processing/02-sort-command.png)

### 3. uniq Command
Identifying and counting duplicate lines.

![uniq command](../screenshots/lab-12-linux-text-processing/03-uniq-command.png)

### 4. wc Command
Counting lines, words, bytes, and characters.

![wc command](../screenshots/lab-12-linux-text-processing/04-wc-command.png)

### 5. cut Command
Extracting specific fields and columns from text files.

![cut command](../screenshots/lab-12-linux-text-processing/05-cut-command.png)

### 6. Text Processing Mini Project
Combining Linux commands to analyse log files.

![text processing practice](../screenshots/lab-12-linux-text-processing/06-text-processing-practice.png)

## Conclusion
Successfully completed Linux text-processing practical exercises using grep, sort, uniq, wc, and cut. These commands provide essential skills for Linux administration, log analysis, and cybersecurity.
