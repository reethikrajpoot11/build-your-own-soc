# Day 10 – Linux File Permissions and Security Monitoring

## 1. Objective
The objective of this lab was to understand Linux file permissions, special permissions, and how to monitor permission changes using the Linux Audit System (`auditd`).

## 2. Understanding Linux File Permissions

Linux permissions determine who can read, modify, or execute files and directories.

Three permission categories:
- **Owner:** The user who owns the file.
- **Group:** Users belonging to the file's group.
- **Others:** All other users.

Three basic permissions:
- **Read (r):** Value 4
- **Write (w):** Value 2
- **Execute (x):** Value 1

### Numeric Permission Examples

| Permission | Numeric Value | Meaning |
|---|---:|---|
| rwx | 7 | Read, write, execute |
| rw- | 6 | Read and write |
| r-x | 5 | Read and execute |
| r-- | 4 | Read only |
| --- |
