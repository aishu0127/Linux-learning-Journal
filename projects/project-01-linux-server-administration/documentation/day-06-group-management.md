# Day 06 – Linux Group Management

## Objective

The objective of this practical was to understand Linux group management, create groups, add users to groups, verify group memberships and remove users from groups.

## Environment

- Operating System: Ubuntu Server
- Virtualization: UTM
- Project: Linux Server Administration
- Lab: Day 06 – Group Management

## Commands Practised

| Command | Description |
|---|---|
| `groupadd` | Creates a new group |
| `groupdel` | Deletes a group |
| `usermod -aG` | Adds users to supplementary groups |
| `gpasswd -d` | Removes users from groups |
| `groups` | Displays group memberships |
| `id` | Displays user and group IDs |
| `getent group` | Displays group information |
| `id -gn` | Displays the primary group name |

## Practical 1 – Check Existing User

Commands:

```bash
id labuser
getent group projectteam
```

Purpose: Checked the existing user account and previously created group.

![Existing User Check](../screenshots/day-06-group-management/day-06-existing-user-check.png)

## Practical 2 – Create Groups

Commands:

```bash
sudo groupadd developers
sudo groupadd securityteam
```

Verification:

```bash
getent group developers
getent group securityteam
```

Purpose: Created two Linux groups named developers and securityteam.

![Create Groups](../screenshots/day-06-group-management/day-06-create-groups.png)

## Practical 3 – Add User to Groups

Command:

```bash
sudo usermod -aG developers,securityteam labuser
```

Verification:

```bash
groups labuser
```

Purpose: Added the labuser account to multiple supplementary groups.

![Add User to Groups](../screenshots/day-06-group-management/day-06-add-user-to-groups.png)

## Practical 4 – Verify Group Memberships

Commands:

```bash
id labuser
getent group developers
getent group securityteam
```

Purpose: Verified user IDs, group IDs and group memberships.

![Verify Group Memberships](../screenshots/day-06-group-management/day-06-verify-group-memberships.png)

## Practical 5 – Remove User from a Group

Command:

```bash
sudo gpasswd -d labuser securityteam
```

Verification:

```bash
groups labuser
getent group securityteam
```

Purpose: Removed labuser from securityteam while retaining other group memberships.

![Remove User from Group](../screenshots/day-06-group-management/day-06-remove-user-from-group.png)

## Practical 6 – Primary and Secondary Groups

Commands:

```bash
id labuser
getent group "$(id -gn labuser)"
```

Purpose: Identified the primary group and understood supplementary group memberships.

![Primary and Secondary Groups](../screenshots/day-06-group-management/day-06-primary-secondary-groups.png)

## Key Learnings

- Learned how to create Linux groups.
- Practised adding users to multiple groups.
- Learned how to verify group memberships.
- Understood primary and supplementary groups.
- Practised removing users from groups.
- Understood how group management helps control access to Linux resources.

## Conclusion

Successfully completed Day 06 – Linux Group Management.

This practical improved my understanding of Linux user and group administration, which is an important skill for Linux System Administration, Cloud Computing and Cybersecurity.
