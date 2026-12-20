# Linux User and Access Management

A hands-on Linux system administration project built on
Red Hat Enterprise Linux (RHEL).

## Project Overview

In this project, I am building a Linux user management
environment for a fictional company called NovaTech.

The company has four departments with different access
requirements. My goal is to create and manage employee
accounts, configure password policies, assign permissions
and control access to departmental resources.

The project is being developed in a virtual laboratory
environment using VMware Workstation.

## Project Status

In progress

## Technologies and Tools

- Red Hat Enterprise Linux 10
- VMware Workstation
- MobaXterm
- Bash
- SSH
- Git and GitHub

## Company Structure

| Department | Employees | Linux Group |
|------------|-----------|-------------|
| IT | Daniel, Ryan | it |
| Finance | Sophia, James | finance |
| Human Resources | Olivia, Lucas | hr |
| Management | Ethan, Amelia | management |

## Project Objectives

- Create and manage local user accounts.
- Configure primary and supplementary groups.
- Implement password aging and expiration policies.
- Manage file and directory permissions.
- Configure restricted administrative privileges.
- Create non-interactive service accounts.
- Customize default user environments.
- Test and document access control.

## Implementation Progress

- [x] [Phase 1 - Environment preparation](docs/01-environment-setup.md)
- [x] [Phase 2 - Group Management](docs/02-group-management.md)
- [x] [Phase 3 - User Account Management](docs/03-user-management.md)
- [x] [Phase 4 - Group Membership Management](docs/04-group-memberships.md)
- [x] [Phase 5 - Password Policies](docs/05-password-policy.md)
- [ ] Phase 6 - Account expiration and locking
- [ ] Phase 7 - Service accounts
- [ ] Phase 8 - File permissions and ownership
- [ ] Phase 9 - Sudo privileges
- [ ] Phase 10 - Default user environment
- [ ] Phase 11 - Testing and troubleshooting
- [ ] Phase 12 - Final documentation

## Planned Linux Commands

| Command | Purpose |
|---------|---------|
| useradd | Create user accounts |
| usermod | Modify user accounts |
| groupadd | Create groups |
| passwd | Manage passwords |
| chage | Configure password aging |
| chmod | Manage permissions |
| chown | Change ownership |
| chgrp | Change group ownership |
| id | Verify user and group information |
| getent | Retrieve account information |
| umask | Control default permissions |
| visudo | Edit and validate sudo rules |

## Testing and Validation

Each configuration will be tested using dedicated
employee accounts.

Testing will include both successful and denied access
attempts to demonstrate that permissions are working
as intended.

## Future Improvements

- Automate account creation using Bash scripts.
- Implement Access Control Lists (ACLs).
- Configure SGID and Sticky Bit permissions.
- Automate configuration using Ansible.

## Disclaimer

This project is created for educational purposes
in a controlled virtual laboratory.

All company and employee names are fictional.
