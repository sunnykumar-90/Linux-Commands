# Linux-Commands

## User & Identity

| Command | Description | Important Flags / Options | Usage Examples |
|---------|-------------|--------------------------|----------------|
| `whoami` | Prints current logged-in user | None | `whoami` |
| `id` | Shows user ID and groups | None | `id` |
| `passwd` | Change user password | None | `passwd` (interactive) |
| `groups` | Show groups current user belongs to | None | `groups` |

---

## File & Directory

| Command | Description | Important Flags / Options | Usage Examples |
|---------|-------------|--------------------------|----------------|
| `ls` | List directory contents | `-l` (detailed), `-a` (hidden files), `-h` (human readable sizes) | `ls -la` |
| `cd` | Change directory | None | `cd /path/to/dir` |
| `pwd` | Print current working directory | None | `pwd` |
| `mkdir` | Create directory | `-p` (create parent dirs if needed) | `mkdir -p new/dir` |
| `touch` | Create empty file or update timestamp | None | `touch file.txt` |
| `rm` | Remove file or directory | `-r` (recursive for directories), `-f` (force) | `rm -rf dir/` |
| `cp` | Copy files/directories | `-r` (recursive) | `cp file.txt backup.txt` |
| `mv` | Move or rename files/directories | None | `mv old.txt new.txt` |
| `find` | Search files/directories | `-name` (search by name), `-type` (file/dir) | `find . -name "*.log"` |

---

## File Permissions & Ownership

| Command | Description | Important Flags / Options | Usage Examples |
|---------|-------------|--------------------------|----------------|
| `chmod` | Change file permissions | `+x` (make executable), `-R` (recursive) | `chmod +x script.sh` |
| `chown` | Change file owner/group | `-R` (recursive) | `chown user:group file.txt` |
| `ls -l` | List detailed info including permissions | None | `ls -l` |

---

## Process Management

| Command | Description | Important Flags / Options | Usage Examples |
|---------|-------------|--------------------------|----------------|
| `ps` | Show running processes | `aux` (detailed all processes) | `ps aux` |
| `top` | Interactive process viewer | None | `top` |
| `kill` | Terminate a process by PID | `-9` (force kill) | `kill 1234` / `kill -9 1234` |
| `jobs` | List background jobs | None | `jobs` |
| `fg` | Bring background job to foreground | Job number | `fg %1` |
| `bg` | Resume stopped job in background | Job number | `bg %1` |

---

## Networking

| Command | Description | Important Flags / Options | Usage Examples |
|---------|-------------|--------------------------|----------------|
| `ping` | Check network connectivity | `-c` (count packets) | `ping -c 4 google.com` |
| `curl` | Transfer data from URL | `-I` (headers only), `-X` (HTTP method) | `curl -I https://example.com` |
| `ssh` | Remote login to another machine | `-p` (port), `-i` (identity file) | `ssh user@host` |

---

## Disk & Memory

| Command | Description | Important Flags / Options | Usage Examples |
|---------|-------------|--------------------------|----------------|
| `df` | Disk space usage | `-h` (human readable) | `df -h` |
| `du` | Directory/file size | `-h` (human readable), `-s` (summary) | `du -sh /var/log` |
| `free` | Memory usage | `-h` (human readable) | `free -h` |

---

## System Info & Management

| Command | Description | Important Flags / Options | Usage Examples |
|---------|-------------|--------------------------|----------------|
| `uname -a` | Show kernel and system info | None | `uname -a` |
| `uptime` | Show system uptime and load | None | `uptime` |
| `systemctl` | Manage systemd services | `start`, `stop`, `restart`, `enable`, `status` | `systemctl status nginx` |
| `journalctl` | View systemd logs | `-f` (follow) | `journalctl -f` |

---

## Package Management (Debian/Ubuntu)

| Command | Description | Important Flags / Options | Usage Examples |
|---------|-------------|--------------------------|----------------|
| `apt-get update` | Update package list | None | `sudo apt-get update` |
| `apt-get install` | Install packages | `-y` (auto yes) | `sudo apt-get install nginx -y` |
| `apt-get upgrade` | Upgrade installed packages | None | `sudo apt-get upgrade` |

---

## Archiving & Compressing

| Command | Description | Important Flags / Options | Usage Examples |
|---------|-------------|--------------------------|----------------|
| `tar` | Archive and compress files | `-c` (create), `-x` (extract), `-z` (gzip), `-v` (verbose), `-f` (file) | `tar -czvf archive.tar.gz dir/` |
| `zip` | Create zip archives | None | `zip archive.zip file1 file2` |
| `unzip` | Extract zip archives | None | `unzip archive.zip` |
