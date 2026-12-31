# Day 03 – Linux Process Management

## 1. Objective

Learn how to identify, monitor and manage running processes in Linux.

## 2. What is a Process?

A process is a program that is currently running in a computer.

Examples:
- Running a Python program.
- Running a Java application.
- Running a web server.

Every process has a unique Process ID (PID).

## 3. Commands Practiced

| Command | Purpose |
|---|---|
| `ps` | Display running processes |
| `ps aux` | Display detailed process information |
| `top` | Monitor processes in real time |
| `jobs` | Display background jobs |
| `jobs -l` | Display background jobs with PIDs |
| `grep` | Search for matching text |
| `kill PID` | Send a termination signal to a process |
| `kill %1` | Send a termination signal to job number 1 |
| `sleep 300 &` | Run a 300-second sleep command in the background |

## 4. Understanding Background Processes

The command:

```bash
sleep 300 &
```

Runs the sleep command in the background for 300 seconds.

The `&` symbol allows the terminal to return immediately instead of waiting for the command to finish.

## 5. Understanding Process Identification

Example:

```text
[1]+ 1234 Running sleep 300 &
```

- `[1]` – Job number
- `1234` – Process ID (PID)
- `Running` – Process status

## 6. Searching for Processes

```bash
ps aux | grep sleep
```

- `ps aux` displays detailed process information.
- `|` (pipe) passes output to another command.
- `grep sleep` searches for processes containing the word sleep.

## 7. Terminating Processes

```bash
kill PID
```

Sends a termination signal to the process.

```bash
kill %1
```

Targets background job number 1 in the current shell.

## 8. Important Learning

- PID identifies a process.
- Job numbers identify background jobs managed by the current shell.
- `jobs -l` displays background jobs with PIDs.
- `ps aux` helps inspect running processes.
- `kill` sends signals to processes.
- `kill -9 PID` forcefully terminates a process.

## 9. Environment Note

Practice was performed using an online BusyBox Linux terminal.

Some commands and options, such as `ps -p PID`, are not supported by this BusyBox version and may differ from standard Ubuntu Linux.

## 10. Key Takeaway

Process management is an important Linux administration skill used in Cloud Operations and DevOps to monitor and troubleshoot running applications.
