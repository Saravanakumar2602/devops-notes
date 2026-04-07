# 🐧 Linux Basics for DevOps

This section covers the fundamentals of Linux and essential terminal commands required for DevOps.  
These notes were created while learning Linux basics and practicing commands.

---

# 📁 Navigation Commands

| Command | Description |
|--------|-------------|
| `pwd` | Show current working directory |
| `ls` | List files and folders |
| `ls -a` | Show hidden files |
| `ls -l` | Long listing format |
| `ls -al` | Hidden + detailed list |
| `cd folder` | Change directory |
| `cd ..` | Move to previous directory |
| `cd ~` | Go to home directory |
| `cd -` | Go to previous location |

---

# 📄 File Commands

| Command | Description |
|--------|-------------|
| `touch file.txt` | Create empty file |
| `cat file.txt` | View file content |
| `cat > file.txt` | Create file and write |
| `cat >> file.txt` | Append to file |
| `head file.txt` | First 10 lines |
| `tail file.txt` | Last 10 lines |
| `less file.txt` | View file page by page |

---

# 📂 Directory Commands

| Command | Description |
|--------|-------------|
| `mkdir folder` | Create directory |
| `mkdir -p a/b/c` | Create nested directories |
| `rmdir folder` | Remove empty directory |
| `rm -r folder` | Delete directory |
| `rm -rf folder` | Force delete directory |

---

# 📑 Copy Move Rename

| Command | Description |
|--------|-------------|
| `cp file1 file2` | Copy file |
| `cp -r dir1 dir2` | Copy directory |
| `mv file folder/` | Move file |
| `mv old new` | Rename file |

---

# ❌ Delete Commands

| Command | Description |
|--------|-------------|
| `rm file.txt` | Delete file |
| `rm -r folder` | Delete folder |
| `rm -rf folder` | Force delete |

---

# 🔎 Search Commands

| Command | Description |
|--------|-------------|
| `find .` | Search current directory |
| `find . -name file.txt` | Find by name |
| `find . -type f` | Find files |
| `find . -type d` | Find directories |
| `locate file.txt` | Locate file |

---

# 🔐 Permission Commands

| Command | Description |
|--------|-------------|
| `chmod 777 file` | Change permission |
| `chmod +x file` | Make executable |
| `chown user file` | Change owner |

---

# 💾 Disk Usage

| Command | Description |
|--------|-------------|
| `df -h` | Disk space usage |
| `du -h` | Directory usage |
| `du -sh folder` | Folder size |

---

# ⚙️ Process Commands

| Command | Description |
|--------|-------------|
| `ps` | Running processes |
| `ps aux` | All processes |
| `top` | Live process monitor |
| `kill PID` | Kill process |

---

# 👤 System Commands

| Command | Description |
|--------|-------------|
| `whoami` | Current user |
| `uname -a` | System info |
| `hostname` | Host name |
| `history` | Command history |

---

# ⭐ Useful Shortcuts

| Shortcut | Description |
|---------|-------------|
| `clear` | Clear terminal |
| `Ctrl + C` | Stop process |
| `Ctrl + L` | Clear screen |
| `Tab` | Auto complete |

---

# 📚 Learning Resource

Learned from: Kunal Kushwaha DevOps/Linux videos

---

# 🚀 DevOps Journey

This is part of my DevOps learning path:

- Linux Basics ✅
- Networking (Next)
- Shell Scripting
- Docker
- Kubernetes
- CI/CD