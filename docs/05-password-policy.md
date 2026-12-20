# Phase 5 - Password Policy Management

## Objective

The objective of this phase is to configure password aging
policies for selected employee accounts using the Linux
chage utility.

## 1. Business Scenario

NovaTech requires a standardized password aging policy
for employee accounts.

I selected two employees from different departments
to demonstrate and verify the proposed configuration.

| Employee | Username | Department |
|----------|----------|------------|
| Daniel Carter | daniel | IT |
| Sophia Miller | sophia | Finance |

## 2. Password Policy Requirements

| Policy | Requirement |
|--------|-------------|
| Minimum password age | 2 days |
| Maximum password age | 90 days |
| Password expiration warning | 7 days |
| Inactivity after password expiration | 14 days |

## 3. Implementation

I configured the password aging policies using the
following commands.

```bash
chage -M 90 -m 2 -W 7 -I 14 daniel
chage -M 90 -m 2 -W 7 -I 14 sophia
```

### Command Explanation

| Parameter | Description |
|-----------|-------------|
| -M | Maximum password age |
| -m | Minimum password age |
| -W | Password expiration warning period |
| -I | Inactivity period after password expiration |
| -l | Display password aging information |

## 4. Verification

I retrieved the password aging information for both
accounts to verify the configuration.

```bash
chage -l daniel
chage -l sophia
```

### Verification Results

| Property | Daniel | Sophia |
|----------|--------|--------|
| Last password change field | Dec 20, 2026 | Dec 20, 2026 |
| Password expires | Mar 20, 2027 | Mar 20, 2027 |
| Password inactive | Apr 03, 2027 | Apr 03, 2027 |
| Account expires | Never | Never |
| Minimum password age | 2 days | 2 days |
| Maximum password age | 90 days | 90 days |
| Warning period | 7 days | 7 days |

This phase validates password aging configuration.
Initial passwords were not assigned, and interactive
authentication was not tested.

## 5. Implementation Screenshot

![Password Policy Verification](screenshots_linux/05-password-policy.png)

## 6. Password Expiration vs Account Expiration

Password expiration determines when a user must change
their password.

Account expiration determines when an account becomes
inaccessible, regardless of password validity.

These settings can be managed independently.

## 7. Results

- [x] Configured maximum password age.
- [x] Configured minimum password age.
- [x] Configured password expiration warnings.
- [x] Configured password inactivity periods.
- [x] Verified both employee accounts.

## 8. What I Learned

- How to manage password aging using chage.
- How to configure password expiration warnings.
- How password inactivity periods work.
- The difference between password and account expiration.
- How to verify account aging information.

## Conclusion

The proposed password aging policy was successfully
configured and verified for two employee accounts.

---

[Previous Phase - Group Membership Management](04-group-memberships.md)

[Back to Project Overview](../README.md)
