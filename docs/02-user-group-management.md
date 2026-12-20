# 02 · Users and groups

I assigned each department a primary group and gave one employee from each department a second membership in `project_team`.

| Department | Primary GID | Employees and UIDs | Project member |
|---|---|---|---|
| IT | 3001 | Daniel 4001, Ryan 4002 | Daniel |
| Finance | 3002 | Sophia 4003, James 4004 | Sophia |
| HR | 3003 | Olivia 4005, Lucas 4006 | Olivia |
| Management | 3004 | Ethan 4007, Amelia 4008 | Ethan |

## Setup

These commands show the group setup and one representative account from the eight I created.

```bash
groupadd -g 3001 it
groupadd -g 3002 finance
groupadd -g 3003 hr
groupadd -g 3004 management
useradd -u 4001 -g it -m -s /bin/bash -c "Daniel Carter" daniel
```

After creating all eight accounts, I used `-aG` to preserve existing memberships.

```bash
groupadd -g 3005 project_team
usermod -aG project_team daniel
usermod -aG project_team sophia
usermod -aG project_team olivia
usermod -aG project_team ethan
```

## Verification

I checked account records with `getent passwd` and home directories with `ls -ld`. Each employee owned a home directory with mode `700`. I also corrected Olivia's surname in the GECOS field from Tailor to Taylor.

`getent group project_team` listed exactly four members. Their individual `id` results confirmed that each retained the primary GID shown above.

[Department groups](screenshots_linux/02-group-creation.png) · [Employee accounts](screenshots_linux/03-user-creation.png)

![Four project members retain their departmental primary groups](screenshots_linux/04-group-memberships.png)

[Previous: Environment](01-environment-setup.md) · [Overview](../README.md) · [Next: Account policies](03-password-account-policies.md)
