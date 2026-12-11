
# Lab 13 – Linux Archive and Backup Management

## Objective
To understand Linux archive and backup management using tar, gzip, and gunzip commands.

## Environment
- Operating System: Ubuntu Linux
- Level: Beginner
- Topic: Linux System Administration

## Commands Practised

| Command | Purpose |
|---|---|
| mkdir | Create directories |
| echo | Create sample file content |
| tar -cvf | Create an archive |
| tar -tvf | List archive contents |
| tar -xvf | Extract an archive |
| gzip | Compress files |
| gunzip | Decompress files |
| tar -czvf | Create a compressed archive |
| tar -xzvf | Extract a compressed archive |

## Practical Exercises

### 1. Create Sample Files
Created a project directory containing three sample text files.

### 2. Create TAR Archive
Used tar -cvf to combine multiple files into one archive.

### 3. Extract TAR Archive
Used tar -xvf to restore files from the archive.

### 4. Compress Using GZIP
Used gzip to compress the TAR archive.

### 5. Decompress Using GUNZIP
Used gunzip to restore the original TAR archive.

### 6. Create Compressed Backup
Used tar -czvf to create a compressed backup directly.

### 7. Restore Compressed Backup
Used tar -xzvf to extract the compressed archive.

## Screenshots

### 1. Sample Files Created
![Sample Files](../screenshots/lab-12-archive-backup/01-sample-files-created.png)

### 2. TAR Archive Created
![TAR Archive](../screenshots/lab-12-archive-backup/02-tar-archive-created.png)

### 3. TAR Archive Extracted
![TAR Extracted](../screenshots/lab-12-archive-backup/03-tar-archive-extracted.png)

### 4. GZIP Compression
![GZIP Compression](../screenshots/lab-12-archive-backup/04-gzip-compression.png)

### 5. GUNZIP Decompression
![GUNZIP Decompression](../screenshots/lab-12-archive-backup/05-gunzip-decompression.png)

### 6. Compressed Backup and Restore
![Backup Restore](../screenshots/lab-12-archive-backup/06-compressed-backup-and-restore.png)

## Key Learnings

- Learned how to create archives using tar.
- Understood the difference between archiving and compression.
- Learned how to compress files using gzip.
- Learned how to decompress files using gunzip.
- Practised creating and restoring compressed backups.

## Real-World Applications

Linux administrators use archive and backup commands to:
- Back up important server configuration files.
- Compress log files to save storage.
- Transfer application files between servers.
- Restore files after accidental deletion or system failure.

## Conclusion

Successfully practised Linux archive and backup management using tar, gzip, and gunzip commands.
