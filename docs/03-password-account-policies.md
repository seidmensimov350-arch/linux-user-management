# 03 · Passwords and account lifecycle

## Password aging

I applied a sample policy to Daniel and Sophia. The minimum interval was 2 days, the maximum age was 90 days, and the warning period was 7 days. The inactivity period began at password expiry and lasted 14 days.

```bash
chage -M 90 -m 2 -W 7 -I 14 daniel
chage -M 90 -m 2 -W 7 -I 14 sophia
chage -l daniel
chage -l sophia
```

Both records showed March 20, 2027 for password expiry and April 3 for inactivity. I verified the stored policy only. These accounts had no initial passwords, so I did not test interactive logins.

[View password aging results](screenshots_linux/05-password-policy.png)

## Account expiration and password locks

Ryan's expiration initially appeared one day early. Setting the date with `TZ=UTC` resolved the discrepancy without changing the VM's time zone.

```bash
TZ=UTC chage -E 2027-06-30 ryan
chage -l ryan
```

I simulated James leaving and returning by setting a past expiration date, checking it, then clearing it.

```bash
chage -E 2026-12-12 james
chage -l james
chage -E -1 james
chage -l james
passwd -S james
passwd -S olivia
```

| Account | Verified result |
|---|---|
| Ryan | Account expiration displayed June 30, 2027. |
| James | Account expiration returned to `never`. His password stayed locked. |
| Olivia | Password status was `L` (locked). |

![Account expiration checks and password lock status](screenshots_linux/06-account-management.png)

[Previous: Users and groups](02-user-group-management.md) · [Overview](../README.md)
