# Day 9: Linux Privilege and Sudo Activity Monitoring

## 1. Objective
The objective of this lab was to understand Linux user privileges and monitor sudo activity using system logs in Kali Linux.

## 2. Tools Used
- Kali Linux
- Linux Terminal
- sudo
- journalctl
- PAM (Pluggable Authentication Modules)

## 3. Understanding Linux User Privileges

Linux uses different user accounts with different permission levels.

- **ritik (UID 1000):** Regular user account.
- **root (UID 0):** Administrator account with full system privileges.
- **sudo:** Allows a permitted user to execute commands with elevated privileges.

Commands used:

```bash
whoami
sudo whoami
sudo -l
```

The `whoami` command displayed `ritik`, while `sudo whoami` displayed `root`.

## 4. Successful Sudo Authentication Monitoring

Command used:

```bash
journalctl | grep 'session opened' | grep sudo | tail -10
```

The logs showed successful privileged sessions, including:

```text
session opened for user root(uid=0) by ritik(uid=1000)
```

This indicates that the regular user `ritik` successfully started a session with root privileges.

## 5. Failed Sudo Authentication Monitoring

A controlled incorrect password attempt was generated to understand failed authentication logging.

Command used:

```bash
journalctl | grep -i sudo | tail -15
```

The logs displayed:

```text
pam_unix(sudo:auth): authentication failure
ritik : 1 incorrect password attempt
```

This demonstrated how Linux records unsuccessful sudo authentication attempts.

## 6. Sudo Command Activity Monitoring

Command used:

```bash
journalctl | grep 'COMMAND=' | tail -10
```

This displayed recorded sudo command activity, including commands such as:

- `whoami`
- `systemctl start ssh`
- `journalctl`

These records help identify which commands users attempt to execute with elevated privileges.

## 7. Authentication Log Analysis

Command used:

```bash
journalctl | grep -i 'authentication failure'
```

The results included authentication failures associated with:

- `sudo:auth` — Sudo authentication.
- `sshd:auth` — SSH authentication.
- `lightdm:auth` — Graphical desktop login authentication.

This demonstrated that Linux authentication activity can be monitored across different services.

## 8. SOC Analyst Observations

During this lab, I learned how to:

- Identify regular and root user accounts.
- Understand Linux user IDs (UIDs).
- Monitor successful sudo sessions.
- Detect failed sudo authentication attempts.
- Review commands requested with elevated privileges.
- Identify authentication failures across Linux services.

Repeated failed sudo attempts may indicate password guessing or an attempt to gain unauthorized administrative access. A SOC analyst should investigate the account, timestamps and related activity.

## 9. Screenshots

Screenshots are stored separately in:

`Linux_Screenshots/Day9_Sudo_Monitoring/`

The screenshots demonstrate successful sudo authentication, failed sudo authentication and incorrect password attempts.

## 10. Conclusion

This lab provided practical experience in Linux privilege monitoring and sudo authentication analysis. Understanding user privileges and reviewing authentication logs are important skills for identifying suspicious activity in Linux environments.
