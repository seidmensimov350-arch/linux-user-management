# 01 · RHEL lab environment

I used a VMware Workstation virtual machine to manage local accounts for NovaTech, a fictional company with four departments. I connected over SSH using MobaXterm and ran the administration commands as root.

## Environment at the start of the lab

| Check | Command | Result |
|---|---|---|
| Effective user | `whoami` | `root` |
| Operating system | `cat /etc/redhat-release` | Red Hat Enterprise Linux 10.3 (Coughlan) |
| Running kernel | `uname -r` | `6.12.0-264.14.1.el10_3.x86_64` |
| Architecture | `hostnamectl` | x86-64 |
| Virtualization | `systemd-detect-virt` | `vmware` |

## Verification

![Terminal showing the RHEL release, running kernel and VMware detection](screenshots_linux/01-environment-setup.png)

[Project overview](../README.md) · [Next: Users and groups](02-user-group-management.md)
