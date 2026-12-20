# Phase 4 - Group Membership Management

## Objective

The objective of this phase is to configure supplementary
group memberships for employees from different departments
while preserving their existing primary groups.

## 1. Business Scenario

NovaTech has introduced a cross-departmental project
requiring selected employees from IT, Finance, HR and
Management to collaborate.

To support this requirement, I created a dedicated
supplementary group called `project_team`.

This group will be used to manage access to shared
project resources in a later phase.

## 2. Group Membership Planning

| Employee | Primary Group | Supplementary Group |
|----------|---------------|---------------------|
| Daniel | it | project_team |
| Ryan | it | — |
| Sophia | finance | project_team |
| James | finance | — |
| Olivia | hr | project_team |
| Lucas | hr | — |
| Ethan | management | project_team |
| Amelia | management | — |

## 3. Creating the Project Group

I created a new group with a predefined GID.

```bash
groupadd -g 3005 project_team
```

| Property | Value |
|----------|-------|
| Group Name | project_team |
| GID | 3005 |
| Purpose | Cross-departmental collaboration |

## 4. Assigning Supplementary Groups

I used the `usermod` command to add selected employees
to the project group.

```bash
usermod -aG project_team daniel
usermod -aG project_team sophia
usermod -aG project_team olivia
usermod -aG project_team ethan
```

### Command Explanation

| Parameter | Description |
|-----------|-------------|
| usermod | Modifies an existing user account |
| -a | Appends supplementary group memberships |
| -G | Specifies supplementary groups |
| project_team | Target group |
| daniel | Target username |

### Why use -aG?

The append option preserves existing supplementary
group memberships.

Using `-G` alone would replace the user's existing
supplementary group list, potentially removing access
to other resources.

## 5. Membership Verification

I verified the project group's membership using:

```bash
getent group project_team
```

### Actual Output

```text
project_team:x:3005:daniel,sophia,olivia,ethan
```

I also verified each employee's individual account
information and group memberships.

```bash
id daniel
id sophia
id ethan
id olivia
```

### Verification Results

| Username | UID | Primary GID | Supplementary GID |
|----------|-----|-------------|-------------------|
| daniel | 4001 | 3001 | 3005 |
| sophia | 4003 | 3002 | 3005 |
| olivia | 4005 | 3003 | 3005 |
| ethan | 4007 | 3004 | 3005 |

## 6. Implementation and Verification Screenshot

![Group Membership Verification](screenshots_linux/04-group-memberships.png)

## 7. Primary vs Supplementary Groups

A primary group is the user's default group and normally
determines the group ownership of newly created files.

Supplementary groups allow users to receive additional
access permissions without changing their primary group.

Each user has one primary group and can belong to
multiple supplementary groups.

## 8. Security Considerations

This configuration supports the Principle of Least
Privilege (PoLP).

Only employees participating in the cross-departmental
project were added to the project group.

Access to shared resources will be configured separately
through filesystem permissions.

## 9. Results

- [x] Created the project_team group.
- [x] Assigned a custom GID.
- [x] Added four selected employees.
- [x] Preserved original primary groups.
- [x] Verified supplementary group memberships.
- [x] Confirmed group membership against the project plan.

## 10. What I Learned

- The difference between primary and supplementary groups.
- How to manage supplementary memberships using usermod.
- Why the append option is important.
- How to verify memberships using id and getent.
- How group-based access supports least privilege.

## Conclusion

The cross-departmental project group was successfully
created and assigned to four employees.

All selected employees retained their original departmental
groups while gaining supplementary project membership.

---

[Previous Phase - User Account Management](03-user-management.md)

[Back to Project Overview](../README.md)
