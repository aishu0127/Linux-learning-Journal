# Day 05 – Linux User Management

## Objective
The objective of this practical was to understand Linux user management, password administration, user account modification, group management and sudo privileges.

## Environment
- Operating System: Ubuntu Server
- Virtualization: UTM
- Project: Linux Server Administration
- Lab: Day 05 – User Management

## Commands Practised

| Command | Description |
|---|---|
| `whoami` | Displays current username |
| `id` | Displays user and group IDs |
| `groups` | Displays group memberships |
| `adduser` | Creates a new user |
| `passwd` | Sets or changes passwords |
| `usermod` | Modifies user accounts |
| `groupadd` | Creates a new group |
| `su` | Switches between users |
| `sudo` | Executes administrative commands |
| `deluser` | Removes a user or group membership |

## Practical 1 – Check Current User

Commands:
```bash
whoami
id
groups
```

Purpose: Identified the currently logged-in user and checked user and group information.

![Current User Information](../screenshots/day-05-user-management/day-05-current-user-info.png)

## Practical 2 – Create a New User

Command:
```bash
sudo adduser labuser
```

Purpose: Created a new Linux user account named `labuser`.

Verification:
```bash
id labuser
ls -ld /home/labuser
```

![Create User](../screenshots/day-05-user-management/day-05-create-user.png)

## Practical 3 – Set User Password

Command:
```bash
sudo passwd labuser
```

Purpose: Set or changed the password for the newly created user.

![Set Password](../screenshots/day-05-user-management/day-05-set-password.png)

## Practical 4 – Modify User Account

Command:
```bash
sudo usermod -c "Linux Lab User" labuser
```

Verification:
```bash
getent passwd labuser
```

Purpose: Modified the descriptive information associated with the user account.

![Modify User](../screenshots/day-05-user-management/day-05-modify-user.png)

## Practical 5 – Group Management

Commands:
```bash
sudo groupadd projectteam
sudo usermod -aG projectteam labuser
groups labuser
```

Purpose: Created a new group and added the user to that group.

![Group Management](../screenshots/day-05-user-management/day-05-group-management.png)

## Practical 6 – Grant Sudo Privileges

Commands:
```bash
sudo usermod -aG sudo labuser
su - labuser
whoami
sudo -l
```

Purpose: Added the user to the sudo group and verified administrative privileges.

![Sudo Privileges](../screenshots/day-05-user-management/day-05-sudo-privileges.png)

## Practical 7 – Remove Sudo Privileges

Commands:
```bash
sudo deluser labuser sudo
groups labuser
```

Purpose: Removed the user from the sudo group without deleting the account.

![Remove Sudo Privileges](../screenshots/day-05-user-management/day-05-remove-sudo.png)

## Key Learnings

- Learned how to create and manage Linux user accounts.
- Learned how to set and change user passwords.
- Understood Linux user IDs and group memberships.
- Learned how to create groups and add users to groups.
- Understood how sudo privileges work.
- Practised granting and revoking administrative privileges.

## Conclusion

Successfully completed Day 05 – Linux User Management.

This practical improved my understanding of Linux account administration, group management and privilege control, which are essential skills for Linux Server Administration and Cybersecurity.
