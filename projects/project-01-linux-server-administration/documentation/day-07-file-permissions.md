# Day 07 – Linux File Permissions

## Objective

The objective of this practical was to understand Linux file permissions, including read, write and execute permissions, and practise modifying file permissions and ownership using chmod and chown.

## Environment

- Operating System: Ubuntu Server
- Virtualization: UTM
- Project: Linux Server Administration
- Lab: Day 07 – File Permissions

## Practical 1 – User and Group Verification

Commands:

```bash
whoami
id labuser
getent group developers
```

Purpose: Checked the current user, existing user account and developers group before starting the file permissions practical.

![User and Group Verification](../screenshots/day-07-file-permissions/01-user-group-check.png)

## Linux Permission Types

| Permission | Symbol | Numeric Value |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

Linux file permissions are divided into three categories:

- **User (u):** File owner.
- **Group (g):** Members of the assigned group.
- **Others (o):** All other users.

## Commands Practised

| Command | Description |
|---|---|
| `ls -l` | Displays file permissions and ownership |
| `ls -ld` | Displays directory permissions |
| `chmod` | Changes file and directory permissions |
| `chown` | Changes file ownership |
| `chgrp` | Changes group ownership |
| `stat` | Displays detailed file information |
| `sudo -u` | Executes a command as another user |

## Practical 2 – Check Existing Permissions

Commands:

```bash
ls -l
ls -l /etc/passwd
stat /etc/passwd
```

Purpose: Inspected Linux file permissions and ownership information.

![Check Permissions](../screenshots/day-07-file-permissions/02-check-permissions.png)

## Practical 3 – Create a Test File

Commands:

```bash
sudo mkdir -p /tmp/day-07-permission-lab

sudo touch /tmp/day-07-permission-lab/report.txt

echo "Linux File Permissions Practical - Day 07" | sudo tee /tmp/day-07-permission-lab/report.txt
```

Purpose: Created a test directory and file for practising permissions.

![Create Test File](../screenshots/day-07-file-permissions/03-create-test-file.png)

## Practical 4 – Change Permissions Using chmod

### Numeric Method

```bash
sudo chmod 755 /tmp/day-07-permission-lab/report.txt

sudo chmod 644 /tmp/day-07-permission-lab/report.txt
```

### Symbolic Method

```bash
sudo chmod u+x /tmp/day-07-permission-lab/report.txt

sudo chmod g-w /tmp/day-07-permission-lab/report.txt

sudo chmod o-r /tmp/day-07-permission-lab/report.txt
```

Purpose: Practised changing file permissions using numeric and symbolic methods.

![chmod Permissions](../screenshots/day-07-file-permissions/04-chmod-permissions.png)

## Practical 5 – Change Ownership Using chown

Commands:

```bash
sudo chown labuser:developers /tmp/day-07-permission-lab/report.txt

ls -l /tmp/day-07-permission-lab/report.txt
```

Additional commands:

```bash
sudo chown labuser /tmp/day-07-permission-lab/report.txt

sudo chgrp developers /tmp/day-07-permission-lab/report.txt
```

Purpose: Changed file ownership and group ownership using chown and chgrp.

![chown Ownership](../screenshots/day-07-file-permissions/05-chown-ownership.png)

## Practical 6 – Group-Based Permissions

Commands:

```bash
sudo chown root:developers /tmp/day-07-permission-lab/report.txt

sudo chmod 640 /tmp/day-07-permission-lab/report.txt

ls -l /tmp/day-07-permission-lab/report.txt
```

Test read permission:

```bash
sudo -u labuser cat /tmp/day-07-permission-lab/report.txt
```

Test write permission:

```bash
sudo -u labuser sh -c 'echo "Testing write permission" >> /tmp/day-07-permission-lab/report.txt'
```

Purpose: Tested group-based read and write access using Linux file permissions.

Expected result:

- Owner (root): Read and write permissions.
- Group (developers): Read-only permission.
- Others: No permissions.

The labuser account can read the file through its developers group membership but cannot modify it.

![Group Permissions](../screenshots/day-07-file-permissions/06-group-permissions-test.png)

## Practical 7 – Directory Permissions

Commands:

```bash
sudo chmod 755 /tmp/day-07-permission-lab

ls -ld /tmp/day-07-permission-lab
```

Purpose: Practised directory permissions and understood the difference between file and directory access.

![Directory Permissions](../screenshots/day-07-file-permissions/07-directory-permissions.png)

## Key Learnings

- Understood read, write and execute permissions.
- Learned the numeric permission system.
- Practised symbolic chmod commands.
- Learned how to change file ownership using chown.
- Understood group ownership using chgrp.
- Practised group-based access control.
- Learned the difference between file and directory permissions.
- Understood how Linux permissions help protect files from unauthorised access.

## Conclusion

Successfully completed Day 07 – Linux File Permissions.

This practical improved my understanding of Linux access control, file ownership and permission management, which are essential skills for Linux System Administration, Cloud Computing and Cybersecurity.
