# Day 2 – Linux Architecture, Directory Structure & File Management

## 1. Linux Architecture

Linux architecture consists of five main components:

- **Hardware:** Physical components such as CPU, RAM, hard disk, and network devices.
- **Kernel:** The core of Linux. It manages hardware, memory, processes, and devices.
- **Shell:** An interface between the user and the kernel. It accepts commands.
- **System Utilities:** Tools used to perform system operations.
- **Applications:** Programs that run on Linux.

## 2. Linux Directory Structure

Linux follows a hierarchical directory structure starting from the root directory `/`.

| Directory | Purpose |
|---|---|
| `/` | Root directory |
| `/home` | Regular users' personal directories |
| `/root` | Root user's home directory |
| `/etc` | Configuration files |
| `/var` | Variable data and logs |
| `/var/log` | System log files |
| `/bin` | Essential user commands |
| `/boot` | Boot-related files |
| `/dev` | Device files |
| `/tmp` | Temporary files |
| `/usr` | Applications and user utilities |

## 3. Basic Navigation Commands

| Command | Purpose |
|---|---|
| `pwd` | Shows current directory |
| `ls` | Lists files and directories |
| `ls -l` | Displays detailed listing |
| `ls -a` | Shows hidden files |
| `ls -la` | Shows all files with details |
| `cd /` | Goes to root directory |
| `cd ~` | Goes to home directory |
| `cd ..` | Moves one directory back |

## 4. Creating Files and Directories

| Command | Purpose |
|---|---|
| `mkdir test` | Creates a directory |
| `mkdir -p A/B/C` | Creates nested directories |
| `touch file.txt` | Creates an empty file |

## 5. Copying, Moving and Deleting

| Command | Purpose |
|---|---|
| `cp file1.txt file2.txt` | Copies a file |
| `cp -r folder1 folder2` | Copies a directory recursively |
| `mv file.txt /tmp/` | Moves a file |
| `mv old.txt new.txt` | Renames a file |
| `rm file.txt` | Deletes a file |
| `rmdir test` | Deletes an empty directory |
| `rm -r folder` | Deletes a directory and its contents |

**Note:** Use `rm` carefully. Deleted files may not be recoverable.

## 6. Practical Exercises

1. Display the current working directory.
2. Navigate to the root directory.
3. List all files, including hidden files.
4. Create a directory named `Linux_Practice`.
5. Create three files inside it.
6. Create a folder named `Backup`.
7. Copy one file into the Backup folder.
8. Rename another file.
9. Move the third file into Backup.
10. Delete one test file.

## 7. What I Learned

- Understood Linux architecture and its components.
- Learned the Linux directory hierarchy.
- Practiced navigating between directories.
- Learned how to create files and directories.
- Practiced copying, moving, renaming, and deleting files.

**Day 2 Status:** Linux Architecture, Directory Structure and Basic File Management – Practical Learning.
