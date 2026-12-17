# Week 3 – Linux foundations (terminal confidence)

## 1. What I did this week

I learned to use Linux from the terminal, with no mouse or desktop. I launched an Ubuntu server on AWS EC2 (`t3.micro`, free-plan eligible, N. Virginia) and named it `linux-practice`. I connected from my browser with EC2 Instance Connect as the user `ubuntu`, so I needed no key pair.

Over two days I practised moving around, editing files, permissions, ownership, `sudo`, server health checks and installing software with `apt`. On day two I started the server again and my files were still there.

## 2. My Linux cheat sheet (in my own words)

### Moving around

| Command | What it does |
|---|---|
| `pwd` | Shows the folder I am in. Mine said `/home/ubuntu`. |
| `ls` and `ls -l` | `ls` lists a folder. `ls -l` adds permissions, owner, size and date. |
| `cd`, `cd ..`, `cd ~` | Go into a folder, up one level, or to my home folder. |

### Files and folders

| Command | What it does |
|---|---|
| `mkdir` and `mkdir -p` | Makes a folder. `-p` also makes missing parent folders. |
| `touch` | Creates an empty file. |
| `cp` | Copies a file: `cp from to`. |
| `mv` | Moves a file. I also use it to rename one. |
| `rm` and `rmdir` | `rm` deletes a file for good (no recycle bin). `rmdir` only removes empty folders. |
| `echo "text" > file` | Writes text to a file and overwrites what was there. |
| `echo "text" >> file` | Adds text to the end of the file. |
| `cat` | Prints what is inside a file. |
| `less` | Shows long output one screen at a time. Press `q` to quit. |

### Permissions, ownership and sudo

| Command | What it does |
|---|---|
| reading `rwx` in `ls -l` | First character: `-` is a file, `d` is a folder. Then three groups: owner, group, others. `r` = read, `w` = write, `x` = run (on a folder: go inside). |
| `chmod +x` and `chmod -x` | Adds or removes permission to run a file. |
| `chmod 644`, `600`, `755`, `700` | r = 4, w = 2, x = 1, added up per group. `644` = `rw-r--r--`, `600` = `rw-------`, `755` = `rwxr-xr-x`, `700` = `rwx------`. |
| `chown owner:group file` | Changes the owner. Needs `sudo`. `chmod` is *what* people can do, `chown` is *who* owns it. |
| `sudo` | Runs one command as root (admin). Powerful, so I use it carefully. |

### Checking the server

| Command | What it does |
|---|---|
| `df -h` | Disk space. The `/` row is the main disk. Mine had 4.4G free. |
| `free -h` and `free -m` | Memory. I trust **available**. Mine had 602Mi available. |
| `uptime` | How long the server has been on. A load of 0.00 means idle. |
| `ps aux` | Lists running programs with their PID. PID 1 starts first. |
| `top` | Live view of running programs. Press `q` to quit. |
| the pipe symbol (the vertical bar) | Sends the output of the left command into the right one. Example: `ps aux \| head -n 5` shows the first 5 lines. |

### Installing software

| Command | What it does |
|---|---|
| `sudo apt update` | Refreshes the list of software. Installs nothing. |
| `sudo apt install tree -y` | Installs `tree`. The `-y` answers yes automatically. |

## 3. Folders-and-permissions exercise

**Goal:** I set up a project with three areas that need different access, and set the permissions for each. I also tested `chown`. A file made with `sudo` belonged to root, so I got `Permission denied`. After `sudo chown ubuntu:ubuntu`, I could write to it.

| Folder | File | Who can do what | Permission |
|---|---|---|---|
| public | readme.txt | everyone reads, only I edit | 644 |
| private | secrets.txt | only me | 600 (folder 700) |
| script | backup.sh | everyone runs, only I edit | 755 |

**My output from `ls -lR ~/project`:**

```
(paste my latest ls -lR ~/project output here)
```

**My output from `tree ~/project`:**

```
/home/ubuntu/project
├── private
│   └── secrets.txt
├── public
│   └── readme.txt
└── script
    └── backup.sh

4 directories, 3 files
```

**Did it match the table?** Yes. `private` was `drwx------`, `secrets.txt` was `-rw-------`, `readme.txt` was `-rw-r--r--` and `backup.sh` was `-rwxr-xr-x`. `backup.sh` printed `backup running`. Two small differences: I misspelled `secrest.txt` and renamed it with `mv`, and I named the folder `script`, not `scripts`.

## 4. Mistakes I made and what they taught me

1. **`~` vs `-`.** I typed `mkdir ~p` instead of `mkdir -p`. It made a real folder called `~p`, which I removed with `rmdir`. Lesson: `-` starts an option and `~` means home. Also, `-R` goes inside folders, but `-r` only reverses the order.
2. **Paths.** I ran `cd practice` while already inside `practice`, and typed `tree /practice` instead of `tree ~/practice`. Lesson: `/` starts at the top, `~/` starts at home, and no prefix starts where I am. When unsure, I run `pwd`.
3. **`>` vs `>>`.** `>` erased my first line. I use `>>` to keep it.
4. **Wrong order.** I ran `rm` before `mv`, so the file did not exist yet. The error message told me exactly that.
5. **Typos and running a text file.** I typed `echoo` and `sude`, and Linux suggested the right command. I ignore its `sudo apt install` line. After `chmod 755`, running `notes.txt` gave `hello: command not found`. Lesson: `x` lets Linux try to run a file, but the contents must be real commands.

## 5. Cost safety

I stopped the EC2 instance (not Terminate) and checked that it said **Stopped**. A running instance uses my free-plan credits, so I stop it after every session. I also stay in one Region, N. Virginia, so leftovers are easy to find.

## 6. How the week felt

Launching my first server was exciting. Seeing it answer `whoami` made the cloud feel real. Most of my errors were small typos or path mix-ups. They were annoying at first, but the error messages said what was wrong, so I fixed each one fast and learned from it.

**Execute** confused me most. I thought it meant seeing a file. It clicked when `./hello.sh` was refused until I ran `chmod +x`, and `cat` still worked after I removed the `x`. Now I know: read = see, write = change, execute = run.

I also saw why Linux separates normal users from root. A mistake as a normal user can't wreck the system, and `sudo` is the deliberate step when I need more power. I want to keep practising until I can type these commands without looking.