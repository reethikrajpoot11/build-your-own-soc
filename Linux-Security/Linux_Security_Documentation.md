# Linux Security Monitoring

## 1. Introduction
This lab focused on understanding Linux security fundamentals using Kali Linux. The objective was to learn how Linux handles users, authentication, processes, services, and system activity from a SOC Analyst's perspective.

## 2. Linux System Fundamentals
We explored basic Linux commands to understand the system environment.

- `whoami` – Displays the current logged-in username.
- `pwd` – Displays the current working directory.
- `ls` – Lists files and directories.
- `cat /etc/os-release` – Displays Linux distribution information.

## 3. Network Connectivity
We checked the network configuration and verified internet connectivity.

- `ip a` – Displays network interfaces and IP addresses.
- `ping -c 4 google.com` – Tests network connectivity by sending four packets.

## 4. SSH Authentication Monitoring
SSH (Secure Shell) provides secure remote access to a Linux system.

We started the SSH service and monitored authentication activity.

- `systemctl status ssh` – Checks the SSH service status.
- `sudo systemctl start ssh` – Starts the SSH service.
- `systemctl is-active ssh` – Checks whether SSH is active.
- `sudo journalctl -u ssh --no-pager -n 20` – Displays recent SSH service logs.

### Failed Authentication
We performed a controlled login attempt using an invalid username and incorrect password.

Important log indicators:
- `Invalid user` – The username does not exist.
- `Failed password` – Authentication failed.
- `authentication failure` – Login verification was unsuccessful.

### Successful Authentication
We logged in using the valid Linux account and identified the successful login record.

Important log indicator:
- `Accepted password` – Authentication succeeded.

The source IP `127.0.0.1` represented localhost, meaning the connection originated from the same machine.

## 5. Linux Login Monitoring
We explored commands used to investigate login sessions and login history.

- `who` – Displays currently logged-in users.
- `who -a` – Displays additional login and system information.
- `last` – Displays previous login sessions.

The `lastb` command and `/var/log/btmp` file were unavailable in this Kali environment. This demonstrated that log locations and tools can vary between Linux distributions and configurations.

## 6. User Account Monitoring
Linux stores account information in `/etc/passwd`.

- `cat /etc/passwd` – Displays account information.
- `getent passwd` – Retrieves account entries.
- `groups ritik` – Displays the groups associated with the user.
- `sudo -l` – Displays the current user's sudo privileges.

Important concepts:
- UID: User ID.
- GID: Group ID.
- Root account: The main administrative account, normally UID 0.
- Regular user: A standard account, commonly assigned UID 1000 or higher.

We also used:

`awk -F: '$3 == 0 {print $1}' /etc/passwd`

This identifies accounts with UID 0, which is important when investigating unexpected administrative accounts.

## 7. Process Monitoring
Processes are programs currently running on a Linux system.

- `ps aux` – Displays running processes.
- `ps aux | grep ssh` – Searches the process list for SSH-related entries.

SOC analysts monitor processes to identify unusual or potentially suspicious activity.

## 8. Service Monitoring
Linux services run in the background and provide important system functions.

Command used:

`systemctl --type=service --state=running`

This displays currently running services.

We also checked the SSH service using:

`systemctl status ssh`

## 9. SOC Analyst Relevance
These activities introduced important Linux security monitoring skills:

- Identifying successful and failed login attempts.
- Investigating unfamiliar usernames and authentication failures.
- Understanding source IP addresses.
- Reviewing login history.
- Identifying privileged accounts.
- Monitoring running processes and services.
- Recognizing unusual administrative access.

## 10. Conclusion
This lab introduced practical Linux security monitoring using Kali Linux. It provided hands-on experience with authentication logs, user accounts, privileges, processes, and services.

These fundamentals will support future investigations involving Linux logs, suspicious login activity, and security monitoring in a SOC environment.
