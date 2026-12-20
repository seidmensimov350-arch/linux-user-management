# Account Expiration and Locking

Configured account expiration and verified password-locking
status for selected employees.

## Temporary Employee

```bash
TZ=UTC chage -E 2027-06-30 ryan
chage -l ryan
```

## Employee Departure and Return

```bash
chage -E 2026-12-12 james
chage -E -1 james
```

## Password Status Verification

```bash
passwd -S james
passwd -S olivia
```

## Results

| User | Account Expiration | Password Status |
|------|-------------------|-----------------|
| Ryan | June 30, 2027 | Not checked |
| James | Never | Locked |
| Olivia | Not checked | Locked |

## Troubleshooting

The expiration date initially appeared one day earlier
than expected. Specifying TZ=UTC resolved the discrepancy.

## Verification

![Account Management](screenshots_linux/06-account-management.png)
