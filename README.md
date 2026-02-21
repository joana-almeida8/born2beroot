<h1 align="center">Born2BeRoot</h1>

<p align="center">
System Administration Project — 42 School
</p>

---

## Description

Born2BeRoot is a system administration project focused on virtualization, Linux server configuration, and security hardening.

The objective was not simply to configure a virtual machine, but to understand how system security, service management, user permissions, and resource control interact within a minimal server environment.

This project was completed as part of the 42 curriculum.

---

## Project Design Philosophy

The virtual machine was configured using a **security-first minimal server approach**.

No graphical interface was installed to:
- Reduce system overhead
- Minimize the attack surface
- Encourage command-line proficiency
- Simulate a lightweight production-style server

Every configuration decision was made with the following priorities:

- Restrict external access  
- Enforce strong authentication policies  
- Limit privilege escalation risks  
- Maintain observability  
- Avoid unnecessary software  

---

## Operating System Choice

The project was implemented using **Debian (stable)**.

### Why Debian?

Debian was selected for its:

- Stability and predictable release cycle  
- Extensive documentation  
- Clean package management system (`apt` / `dpkg`)  
- Accessibility for system administration learning  

While Rocky Linux (RHEL-based) is more enterprise-oriented, Debian provides a strong balance between production reliability and learning clarity.

---

## Debian vs Rocky Linux

| Feature | Debian | Rocky Linux |
|----------|----------|--------------|
| Distribution Type | Community-driven distribution | Enterprise-focused, RHEL-compatible distribution |
| Stability Model | Stable long-term releases | Enterprise-grade stability aligned with Red Hat |
| Package Manager | `apt` / `dpkg` | `dnf` / `rpm` |
| Default Security Module | AppArmor | SELinux |
| Learning Curve | Beginner-friendly | More complex configuration |
| Typical Usage | General servers, development | Enterprise production systems |

Debian was chosen to prioritize learning efficiency without sacrificing production-grade stability.

---

## Security & System Configuration

### Partitioning (Bonus Section)

Multiple encrypted logical partitions were configured using **LVM**.

This allowed:

- Flexible disk management  
- Logical separation of system components  
- Better control over storage allocation  
- Encrypted data protection  

The partitioning scheme was designed for structure and scalability rather than complexity.

---

### User & Authentication Policies

- Password expiration every 30 days  
- Minimum 2 days between password changes  
- 7-day expiration warning  
- Strong complexity enforcement (length, character rules)  
- Root password compliant with policy  

The principle of least privilege was applied consistently.

A non-root user was created and assigned to appropriate groups (`sudo`, `user42`).

---

### Sudo Configuration

Sudo was configured with:

- Limited authentication attempts (3)  
- Custom error message  
- Full logging of inputs and outputs  
- Restricted executable paths  
- TTY mode enabled  

Logs are stored in `/var/log/sudo/`.

---

### Firewall & SSH

- SSH service running on port **4242**
- Root SSH login disabled  
- UFW firewall enabled at boot  
- Only port 4242 allowed  

The system starts with firewall protection active.

---

## Monitoring Script

A Bash script (`monitoring.sh`) was created and scheduled via `cron`.

It broadcasts system information using `wall` every 10 minutes and at startup.

Displayed information includes:

- OS architecture and kernel version  
- Physical and virtual CPU count  
- RAM and disk usage  
- CPU load percentage  
- Last reboot time  
- LVM status  
- Active TCP connections  
- Logged-in users  
- IPv4 and MAC address  
- Number of sudo commands executed  

The script was designed for clarity, reliability, and zero runtime errors.

---

## Technical Comparison Summary

| Component | Selected | Rationale |
|------------|------------|------------|
| OS | Debian | Stable and learning-focused |
| Security Module | AppArmor | Native Debian integration |
| Firewall | UFW | Simple and effective rule management |
| Virtualization | VirtualBox | Broad compatibility and tooling support |

---

## Instructions

To recreate the environment:

1. Install Debian (stable) on VirtualBox.
2. Configure encrypted LVM partitions.
3. Install and configure SSH (port 4242).
4. Configure UFW firewall.
5. Implement password and sudo policies.
6. Add a monitoring script and schedule via cron.

---

## Resources

- Debian Official Documentation  
- Linux man pages  
- 42 Born2beRoot subject PDF  

AI assistance was used for:
- README structuring  
- Refining technical explanations  
- Formatting and organization  
