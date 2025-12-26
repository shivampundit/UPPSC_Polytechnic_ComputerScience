# Chapter 08: UNIX and Linux Commands

## 1. Introduction to UNIX/Linux
UNIX and Linux are powerful, multiuser, multitasking operating systems widely used in servers, desktops, and embedded systems. Mastery of their command-line tools is essential for system administration, programming, and troubleshooting.

## 2. Basic UNIX/Linux Commands
- `ls`: List directory contents. Use `ls -l` for detailed listing, `ls -a` to show hidden files.
- `cd`: Change directory. `cd ~` goes to home, `cd ..` moves up one level.
- `pwd`: Print working directory.
- `cp`, `mv`, `rm`: Copy, move, and remove files. Use `-r` for directories.
- `mkdir`, `rmdir`: Create and remove directories.
- `cat`, `more`, `less`: View file contents. `less` allows scrolling.
- `touch`: Create empty file or update timestamp.
- `echo`: Print text or variables to the terminal.
- `man`, `info`: Access manual pages and documentation.

## 3. File and Directory Management
- **Permissions:**
  - `chmod`: Change file permissions (e.g., `chmod 755 file`).
  - `chown`: Change file owner (e.g., `chown user file`).
  - `chgrp`: Change group ownership.
- **Links:**
  - `ln file link`: Create hard link.
  - `ln -s file symlink`: Create symbolic (soft) link.
- **Find/Search:**
  - `find /path -name '*.txt'`: Find files by name.
  - `grep 'pattern' file`: Search for text in files.
  - `locate filename`: Quickly find files by name.

## 4. Process Management Commands
- `ps`: Show running processes. `ps aux` for all processes.
- `top`, `htop`: Real-time process monitoring. `htop` is interactive.
- `kill`, `pkill`, `killall`: Terminate processes by PID or name.
- `bg`, `fg`, `jobs`: Manage background/foreground jobs.
- `nice`, `renice`: Set or change process priority.
- `nohup`, `&`: Run processes immune to hangups or in background.

## 5. File Permissions and Security
- **Permission Types:** Read (r), write (w), execute (x).
- **User Classes:** Owner (u), group (g), others (o).
- **Changing Permissions:**
  - Symbolic: `chmod u+x file`, `chmod go-w file`.
  - Numeric: `chmod 755 file` (rwxr-xr-x).
- **Viewing Permissions:** `ls -l` shows permissions, owner, group, size, and timestamps.
- **Special Permissions:**
  - Setuid, setgid, sticky bit for advanced control.

## 6. Shell Scripting Basics
- **Shebang:** `#!/bin/bash` at script start specifies interpreter.
- **Variables:** `VAR=value`, access with `$VAR`.
- **Input/Output:** `read`, `echo`, redirection (`>`, `>>`, `<`), pipes (`|`).
- **Control Structures:**
  - `if [ condition ]; then ... fi`
  - `for VAR in list; do ... done`
  - `while [ condition ]; do ... done`
  - `case $VAR in ... esac`
- **Functions:**
  - `myfunc() { ... }`
- **Execution:** `bash script.sh` or `./script.sh` (must be executable).
- **Comments:** Start with `#`.

## 7. System Components and Utilities
- **Editors:** `vi`, `nano`, `emacs` for editing files.
- **Networking:**
  - `ping`: Test connectivity.
  - `ifconfig`, `ip`: Configure/view network interfaces.
  - `netstat`, `ss`: View network connections.
  - `ssh`, `scp`, `rsync`: Secure remote access and file transfer.
- **I/O Devices:**
  - `mount`, `umount`: Attach/detach filesystems.
  - `df`: Disk space usage.
  - `du`: Directory/file space usage.
- **Inter-Process Communication:**
  - Pipes (`|`), `xargs`, `tee` for chaining commands and data flow.
  - `mkfifo` for named pipes.

## 8. Advanced Topics
- **Package Management:** `apt`, `yum`, `dnf`, `zypper`, `pacman` for installing/updating software.
- **System Monitoring:** `vmstat`, `iostat`, `free`, `uptime` for resource usage.
- **Crontab:** Schedule recurring tasks.
- **Log Files:** Located in `/var/log`.
- **User Management:** `useradd`, `passwd`, `usermod`, `groups`.

---
## Advanced Topics
- **Pipelines & Redirection:** Efficient data flow; subshells; process substitution.
- **Job Control:** `nohup`, `disown`, `screen/tmux` for persistent sessions.
- **Security:** `sudo` policies, `auditd`, SELinux contexts; log analysis.
- **Networking Tools:** `tcpdump`, `nmap`, `ss`, `ethtool`, `nc` for diagnostics.
- **Performance:** `perf`, `pidstat`, `sar`, `iotop`; locating bottlenecks.
- **Automation:** `make`, `cron`, `systemd` units and timers; service management.
