# Phase 3 - User Account Management

## Objective

The objective of this phase is to create employee accounts
for NovaTech and assign each employee to their respective
department.

Each account is configured with a unique User ID (UID),
a primary group, a personal home directory, a login shell
and the employee's full name.

## 1. User Account Planning

Before creating the accounts, I prepared a user allocation
table to maintain consistency across departments.

| Full Name | Username | UID | Primary Group | GID |
|-----------|----------|-----|---------------|-----|
| Daniel Carter | daniel | 4001 | it | 3001 |
| Ryan Wilson | ryan | 4002 | it | 3001 |
| Sophia Miller | sophia | 4003 | finance | 3002 |
| James Anderson | james | 4004 | finance | 3002 |
| Olivia Taylor | olivia | 4005 | hr | 3003 |
| Lucas Brown | lucas | 4006 | hr | 3003 |
| Ethan Davis | ethan | 4007 | management | 3004 |
| Amelia Morgan | amelia | 4008 | management | 3004 |

I selected the 4001-4008 UID range for employee accounts
and the 3001-3004 GID range for departmental groups.

## 2. User Account Creation

I used the `useradd` command to create eight local user
accounts with predefined account properties.

### IT Department

```bash
useradd -u 4001 -g it -m -s /bin/bash -c "Daniel Carter" daniel
useradd -u 4002 -g it -m -s /bin/bash -c "Ryan Wilson" ryan
```

### Finance Department

```bash
useradd -u 4003 -g finance -m -s /bin/bash -c "Sophia Miller" sophia
useradd -u 4004 -g finance -m -s /bin/bash -c "James Anderson" james
```

### Human Resources Department

```bash
useradd -u 4005 -g hr -m -s /bin/bash -c "Olivia Taylor" olivia
useradd -u 4006 -g hr -m -s /bin/bash -c "Lucas Brown" lucas
```

### Management Department

```bash
useradd -u 4007 -g management -m -s /bin/bash -c "Ethan Davis" ethan
useradd -u 4008 -g management -m -s /bin/bash -c "Amelia Morgan" amelia
```

## 3. Command Explanation

The following example demonstrates the parameters used
during account creation.

```bash
useradd -u 4001 -g it -m -s /bin/bash -c "Daniel Carter" daniel
```

| Parameter | Description |
|-----------|-------------|
| useradd | Creates a new local user |
| -u | Specifies a custom User ID |
| -g | Assigns the primary group |
| -m | Creates the user's home directory |
| -s | Specifies the login shell |
| -c | Sets the GECOS comment field |
| daniel | Defines the username |

## 4. Understanding UID, GID and GECOS

### UID (User ID)

A numerical identifier used by Linux to identify a user
and associate filesystem ownership with that account.

### GID (Group ID)

A numerical identifier assigned to a group. Multiple
employees can share the same primary group while
maintaining individual UIDs.

### GECOS Field

The GECOS field stores additional information about
a user account, such as the employee's full name.

Example account entry:

```text
daniel:x:4001:3001:Daniel Carter:/home/daniel:/bin/bash
```

| Field | Value |
|-------|-------|
| Username | daniel |
| Password placeholder | x |
| UID | 4001 |
| Primary GID | 3001 |
| GECOS | Daniel Carter |
| Home directory | /home/daniel |
| Login shell | /bin/bash |

## 5. User Account Verification

I used the `getent` command to retrieve account information
and compare it with the original user allocation table.

```bash
getent passwd daniel ryan sophia james olivia lucas ethan amelia
```

The output confirmed that all eight accounts had the
expected usernames, UIDs, primary GIDs, home directory
paths and login shells.

## 6. Home Directory Verification

I verified the ownership and permissions of each
employee's home directory.

```bash
cd /home
ls -ld daniel ryan sophia james olivia lucas ethan amelia
```

### Observed Permissions

```text
drwx------
```

| Permission Class | Permissions | Numeric |
|------------------|-------------|---------|
| Owner | rwx | 7 |
| Group | --- | 0 |
| Others | --- | 0 |

All employee home directories were created with 700
permissions.

This configuration restricts ordinary access to each
home directory to its respective owner, even when
employees belong to the same departmental group.

## 7. Troubleshooting

During account verification, I identified a spelling
mistake in Olivia's GECOS field.

The original entry contained "Olivia Tailor" instead
of "Olivia Taylor".

The account information can be corrected using:

```bash
usermod -c "Olivia Taylor" olivia
```

The updated account information was verified using:

```bash
getent passwd olivia
```

This demonstrated how existing account information
can be modified without deleting and recreating a user.

## 8. Implementation and Verification Screenshot

![Employee Account Creation and Verification](screenshots_linux/03-user-creation.png)

## 9. Results

- [x] Eight employee accounts created
- [x] Unique UIDs assigned
- [x] Departmental primary groups assigned
- [x] Personal home directories created
- [x] Home directory ownership verified
- [x] Home directory permissions verified
- [x] Bash login shells configured
- [x] GECOS information verified
- [x] Account information corrected successfully

## 10. What I Learned

- How to create multiple employee accounts in RHEL.
- How to assign custom UIDs and primary groups.
- How to configure login shells and home directories.
- How to manage employee information using GECOS.
- How to modify existing accounts using usermod.
- How to verify account properties and directory permissions.

## Conclusion

All eight employee accounts were successfully created
and assigned to their respective departments.

The next phase will focus on supplementary group
memberships and cross-departmental access requirements.

---

[Previous Phase - Group Management](02-group-management.md)

[Back to Project Overview](../README.md)
