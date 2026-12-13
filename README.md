# Class 2 – Linux Commands

## Overview
This practical focuses on understanding and using essential Linux command-line operations in an Ubuntu environment.

The exercises covered directory navigation, file listing, user identification, and command history.

## Environment

| Component | Details |
|---|---|
| Cloud Provider | AWS |
| Platform | EC2 |
| Operating System | Ubuntu 26.04.1 LTS |
| Instance Type | t3.micro |
| User | ubuntu |

## Commands Practiced

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory |
| `ls` | Lists directory contents |
| `ls -la` | Displays all files, including hidden files, in detailed format |
| `ls -l` | Displays files in long-listing format |
| `ls -lh` | Displays file sizes in human-readable format |
| `cd ~` | Navigates to the user's home directory |
| `cd /` | Navigates to the root directory |
| `cd -` | Returns to the previous working directory |
| `whoami` | Displays the current username |
| `id` | Displays user and group identification information |
| `history` | Displays previously executed commands |

## Practical Execution

### 1. Working Directory
```bash
pwd
```
Output:
`/home/ubuntu`

### 2. Listing Directory Contents
```bash
ls
ls -la
ls -l
ls -lh
```

The commands were used to inspect directory contents, hidden files, permissions, and file sizes.

### 3. Directory Navigation
```bash
cd ~
pwd

cd /
pwd
ls

cd -
pwd
```

Successfully navigated between the home directory, filesystem root, and previous working directory.

### 4. User Identification
```bash
whoami
id
```

Observed user:
- Username: `ubuntu`
- UID: `1000`
- Primary GID: `1000`

### 5. Command History
```bash
history
```

Displayed the previously executed shell commands.

## Key Learnings

- Understanding the Linux filesystem structure.
- Navigating directories through the terminal.
- Identifying hidden files and directories.
- Understanding basic file listing options.
- Checking current user and group information.
- Reviewing previously executed commands.

## Practical Report

The detailed practical report is available in:

`Class-2-Linux-Commands-Practical.docx`

## Conclusion

This practical strengthened familiarity with the Linux command line and introduced essential commands used for everyday navigation, system inspection, and user identification.
