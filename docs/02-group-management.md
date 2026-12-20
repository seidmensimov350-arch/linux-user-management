# Phase 2 - Department Group Management

## Objective

The objective of this phase is to create dedicated Linux groups
for each department within NovaTech.

These groups will provide the foundation for managing employee
access to departmental files, directories and shared resources.

## 1. Group Planning

Before creating the groups, I assigned a unique Group ID (GID)
to each department to maintain a consistent naming and
identification structure.

| Department | Group Name | GID |
|------------|------------|------|
| Information Technology | it | 3001 |
| Finance | finance | 3002 |
| Human Resources | hr | 3003 |
| Management | management | 3004 |

## 2. Group Creation

I used the `groupadd` command with the `-g` option
to create groups with predefined GIDs.

```bash
groupadd -g 3001 it
groupadd -g 3002 finance
groupadd -g 3003 hr
groupadd -g 3004 management
```

### Command Explanation

| Parameter | Description |
|-----------|-------------|
| groupadd | Creates a new local group |
| -g | Specifies a custom Group ID |
| 3001 | Assigned numeric group identifier |
| it | Name of the group |

## 3. Group Verification

After creating the groups, I used the `getent` command
to verify their existence and assigned GIDs.

```bash
getent group it finance hr management
```

### Actual Output

```text
it:x:3001:
finance:x:3002:
hr:x:3003:
management:x:3004:
```

### Understanding the Output

Each group entry contains four fields separated by colons.

| Field | Description |
|-------|-------------|
| Group name | Name of the Linux group |
| x | Group password placeholder |
| GID | Numeric group identifier |
| Member list | Explicitly listed group members |

The member lists are currently empty. Employee accounts
and group memberships will be configured in the next phases.

## 4. Verification Screenshot

![Department Group Creation](screenshots_linux/02-group-creation.png)

## 5. Results

- [x] IT department group created
- [x] Finance department group created
- [x] HR department group created
- [x] Management department group created
- [x] Custom GIDs assigned
- [x] All group IDs verified successfully

## 6. What I Learned

- How to create local groups in RHEL.
- How to assign custom Group IDs.
- How Linux identifies groups using numeric identifiers.
- How to retrieve group information using getent.
- How departmental groups simplify access management.

## Conclusion

All four departmental groups were successfully created
and verified. The environment is ready for employee account
creation and group membership configuration.

---

[Previous Phase - Environment Setup](01-environment-setup.md)

[Back to Project Overview](../README.md)
