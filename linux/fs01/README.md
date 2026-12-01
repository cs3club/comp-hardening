# Yabe Competitive Hardening

Ansible hardening playbooks for the Yabe infrastructure.

## Structure

```
comp-hardening/
└── linux/
    └── fs01/     # FS01 file server hardening (Rocky Linux)
```

## Usage

```bash
cd linux/fs01
ansible-playbook site.yml          # full hardening run
ansible-playbook site.yml --tags <tag>  # run one module
```

## Tags

| Tag | Description |
|-----|-------------|
| `firewall` | Restrict all services to internal network |
| `selinux` | SELinux contexts and booleans |
| `ftps` | FTPS with TLS cert from internal CA |
| `ssh` | SSH hardening |
| `sysctl` | Kernel hardening parameters |
| `password` | Password policy and aging |
| `auditd` | Audit rules and logging |
| `fail2ban` | Brute force protection |
| `banner` | Login warning banner |
| `umask` | Secure default umask |
| `su` | Restrict su to wheel group |
| `accounts` | Inactive account lockout |
| `usb` | Disable USB storage |
| `logrotate` | Log rotation for service logs |
| `packages` | Remove unnecessary packages |
| `updates` | Automatic security updates |
| `coredump` | Disable core dumps |
| `cron` | Restrict cron to authorized users |

## Requirements
- Ansible 2.14+
- `ansible.posix` collection
- `community.general` collection
- `community.sops` collection
- SOPS with age key configured

## Adding a new server

Create a folder under the appropriate OS directory:
```
linux/<servername>/
windows/<servername>/
```

Follow the same structure as `linux/fs01/`.
