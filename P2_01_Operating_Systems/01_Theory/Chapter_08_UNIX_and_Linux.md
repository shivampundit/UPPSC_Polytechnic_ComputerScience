# Chapter 8: UNIX/Linux Commands and Utilities

## Linux System Components

```
┌──────────────────────────────────────┐
│           User Applications           │
├──────────────────────────────────────┤
│      Shell (bash, zsh, sh)           │
├──────────────────────────────────────┤
│      System Libraries (glibc)        │
├──────────────────────────────────────┤
│  System Call Interface               │
├──────────────────────────────────────┤
│          Linux Kernel                 │
│  ┌──────┬──────┬──────┬───────────┐  │
│  │Process│Memory│ VFS  │ Network   │  │
│  │Mgmt   │Mgmt  │(File)│ Stack     │  │
│  ├──────┼──────┼──────┤           │  │
│  │ I/O  │Device│Security│IPC      │  │
│  │Sched │Driver│Module  │         │  │
│  └──────┴──────┴──────┴───────────┘  │
├──────────────────────────────────────┤
│           Hardware                    │
└──────────────────────────────────────┘
```

---

## Essential Commands

### File and Directory Management

| Command | Function | Example |
|---|---|---|
| `ls` | List directory contents | `ls -la` (long format, all files including hidden) |
| `cd` | Change directory | `cd /home/user` |
| `pwd` | Print working directory | `pwd` |
| `mkdir` | Create directory | `mkdir -p dir1/dir2` (create parents) |
| `rmdir` | Remove empty directory | `rmdir mydir` |
| `cp` | Copy files/directories | `cp -r src/ dest/` (recursive copy) |
| `mv` | Move/rename | `mv old.txt new.txt` |
| `rm` | Remove files | `rm -rf dir/` (recursive force) |
| `touch` | Create empty file or update timestamp | `touch file.txt` |
| `find` | Search files | `find / -name "*.conf" -type f` |
| `locate` | Fast file search (uses database) | `locate file.txt` |
| `ln` | Create links | `ln -s target link` (symbolic link) |

### File Viewing and Processing

| Command | Function | Example |
|---|---|---|
| `cat` | Display file contents | `cat file.txt` |
| `less` / `more` | Paginated display | `less file.txt` |
| `head` | First n lines | `head -20 file.txt` |
| `tail` | Last n lines | `tail -f logfile` (follow mode) |
| `grep` | Search for pattern | `grep -rn "error" /var/log/` |
| `sort` | Sort lines | `sort -k2 -n data.txt` (by 2nd field, numeric) |
| `uniq` | Remove duplicates | `sort file | uniq -c` (count occurrences) |
| `wc` | Word/line/char count | `wc -l file.txt` (line count) |
| `cut` | Extract columns | `cut -d: -f1 /etc/passwd` |
| `awk` | Pattern scanning/processing | `awk '{print $1, $3}' file` |
| `sed` | Stream editor | `sed 's/old/new/g' file` |

### Permissions

```
File permissions:  rwxrwxrwx
                   │  │  │
                   │  │  └── Others
                   │  └───── Group
                   └──────── Owner

Numeric: r=4, w=2, x=1
  Example: 755 = rwxr-xr-x
```

| Command | Function | Example |
|---|---|---|
| `chmod` | Change permissions | `chmod 644 file.txt` |
| `chown` | Change owner | `chown user:group file` |
| `chgrp` | Change group | `chgrp staff file` |

### Process Management

| Command | Function | Example |
|---|---|---|
| `ps` | List processes | `ps aux` (all processes) |
| `top` / `htop` | Real-time process monitor | `top -u user` |
| `kill` | Send signal to process | `kill -9 PID` (SIGKILL) |
| `killall` | Kill by name | `killall firefox` |
| `bg` / `fg` | Background/foreground job | `bg %1`, `fg %1` |
| `jobs` | List background jobs | `jobs -l` |
| `nice` | Run with modified priority | `nice -n 10 command` |
| `nohup` | Run immune to hangups | `nohup long_job &` |

### System Information

| Command | Function |
|---|---|
| `uname -a` | System information (kernel, hostname, arch) |
| `df -h` | Disk space usage |
| `du -sh dir/` | Directory size |
| `free -h` | Memory usage |
| `uptime` | System uptime and load averages |
| `who` | Logged-in users |
| `dmesg` | Kernel ring buffer (boot messages) |

### Networking

| Command | Function |
|---|---|
| `ifconfig` / `ip addr` | Network interface configuration |
| `ping host` | Test connectivity |
| `netstat -tuln` | Active connections and listening ports |
| `ss -tuln` | Socket statistics (modern netstat) |
| `traceroute host` | Trace packet route |
| `curl URL` | Transfer data from/to server |
| `scp file user@host:path` | Secure copy over SSH |
| `ssh user@host` | Secure remote login |

---

## Linux Editors

| Editor | Type | Complexity |
|---|---|---|
| **vi/vim** | Terminal-based, modal (command/insert mode) | Powerful, steep learning curve |
| **nano** | Terminal-based, modeless | Simple, beginner-friendly |
| **emacs** | Terminal/GUI, extensible | Very powerful, many shortcuts |
| **gedit** | GUI text editor (GNOME) | Simple GUI |

### Vi/Vim Modes

| Mode | Key | Purpose |
|---|---|---|
| **Normal** | ESC | Navigation, commands |
| **Insert** | i, a, o | Text input |
| **Visual** | v | Select text |
| **Command** | : | Execute commands (:wq, :q!, :set number) |

---

## Linux Process Management

### Process Scheduling

Linux uses the **Completely Fair Scheduler (CFS)** for normal processes:
- Based on virtual runtime (vruntime)
- Processes with less CPU time are prioritized
- Red-black tree for $O(\log n)$ next-process selection

**Real-time scheduling:** SCHED_FIFO (FIFO within priority) and SCHED_RR (round-robin within priority).

### Linux Memory Management

- Demand paging with copy-on-write for fork()
- Page cache for disk I/O
- Slab allocator for kernel objects
- OOM Killer when memory exhausted

---

## Linux Security

| Feature | Description |
|---|---|
| **User/Group permissions** | rwx for user, group, others |
| **Root account** | Superuser with unrestricted access |
| **sudo** | Temporary elevated privileges |
| **SELinux / AppArmor** | Mandatory Access Control enforcement |
| **iptables / nftables** | Firewall (packet filtering) |
| **SSH** | Encrypted remote access (replace telnet) |
| **PAM** | Pluggable Authentication Modules |

---

## Linux IPC

| Mechanism | System Call | Description |
|---|---|---|
| **Pipe** | `pipe()` | Unidirectional parent-child stream |
| **Named pipe (FIFO)** | `mkfifo()` | Named, any process can connect |
| **Message queue** | `msgget(), msgsnd(), msgrcv()` | Typed messages in kernel queue |
| **Shared memory** | `shmget(), shmat()` | Fastest IPC; needs synchronization |
| **Semaphore** | `semget(), semop()` | Synchronization between processes |
| **Unix domain socket** | `socket(AF_UNIX, ...)` | Bidirectional local communication |
| **Signal** | `kill(), signal()` | Asynchronous notification |
