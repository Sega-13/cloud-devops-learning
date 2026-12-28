# Day 02 – Linux File Permissions

## Objective
Learn how Linux file permissions work and how to modify them using the `chmod` command.

## 1. Understanding Linux Permissions

Linux provides three types of permissions:

- `r` – Read (4)
- `w` – Write (2)
- `x` – Execute (1)

Permissions are assigned to three categories:

- `u` – Owner
- `g` – Group
- `o` – Others

## 2. Common Permission Values

| Permission | Numeric value |
|---|---:|
| `rwx` | 7 |
| `rw-` | 6 |
| `r-x` | 5 |
| `r--` | 4 |
| `---` | 0 |

## 3. Commands Practiced

```bash
mkdir ass-2
cd ass-2
touch employee.txt
touch deploy.sh
ls -l

chmod 600 employee.txt
chmod 755 deploy.sh

ls -l
```

## 4. Mini Project

**Task 1:** Set `employee.txt` permissions to `600`.

Expected permission:

```text
-rw-------
```

**Task 2:** Set `deploy.sh` permissions to `755`.

Expected permission:

```text
-rwxr-xr-x
```

## 5. Important Learning

- `chmod` is used to change file permissions.
- `600` means owner has read and write permissions.
- `755` means owner has read, write and execute permissions, while group and others have read and execute permissions.
- `ls -l` displays file permissions.
- `chmod g-r filename` removes group read permission.

## 6. Key Takeaway

Linux file permissions are important for controlling access to files and directories, especially in server administration and DevOps.
