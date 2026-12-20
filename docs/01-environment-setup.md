# Phase 1 - Environment Setup

## Objective

The objective of this phase is to prepare and verify
the Linux environment before implementing user and
access management configurations.

## Lab Environment

| Component | Details |
|-----------|---------|
| Operating System | Red Hat Enterprise Linux 10.3 |
| OS Codename | Coughlan |
| Kernel Version | 6.12.0-264.14.1.el10_3.x86_64 |
| Architecture | x86_64 |
| Virtualization | VMware Workstation |
| Hardware Model | VMware20,1 |
| Remote Access | SSH |
| Terminal Client | MobaXterm |
| Administrative User | root |

## 1. Verify Administrative Access

```bash
whoami
```

This command displays the effective username
of the current session.

### Output

```text
root
```

## 2. Verify System Information

```bash
hostnamectl
```

I used this command to identify the operating system,
kernel version, hardware model, architecture and
virtualization environment.

## 3. Check Operating System Version

```bash
cat /etc/redhat-release
```

### Output

```text
Red Hat Enterprise Linux release 10.3 (Coughlan)
```

## 4. Check Running Kernel Version

```bash
uname -r
```

### Output

```text
6.12.0-264.14.1.el10_3.x86_64
```

## 5. Verify Virtualization Technology

```bash
systemd-detect-virt
```

### Output

```text
vmware
```

## Verification Screenshot

![RHEL Environment Setup](screenshots_linux/01-environment-setup.png)
## Results

- [x] Administrative access verified
- [x] Operating system version identified
- [x] Running kernel version verified
- [x] System architecture identified
- [x] Virtualization environment confirmed

## Conclusion

The RHEL virtual machine is operational and accessible
through SSH. Administrative access has been verified,
and the environment is ready for departmental group
and user account configuration.

## Next Phase

Phase 2 - Department Group Management
