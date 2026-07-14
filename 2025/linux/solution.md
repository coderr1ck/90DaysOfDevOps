# Week 2 - Linux System Administration & Automation

## 90 Days of DevOps - 2025 Edition

## Objective

This assignment focuses on the fundamental Linux administration tasks that every DevOps Engineer performs regularly. The goal is to understand not only **how** to execute Linux commands but also **why** they are used in real-world production environments.

---

# Table of Contents

1. User & Group Management
2. File & Directory Permissions
3. Log File Analysis
4. Volume Management
5. Process Management
6. Backup Automation using Shell Script
7. Bonus Tasks
8. Conclusion

---

# 1. User & Group Management

## Objective

Create a dedicated user for development work, organize users into groups, provide administrative privileges, and control SSH access.

## Why is this important?

In production systems:

- Every person should have an individual account.
- Permissions should be assigned using groups instead of configuring each user individually.
- Administrative privileges should only be granted when necessary.
- SSH access should be restricted to improve server security.

This follows the **Principle of Least Privilege**, where users receive only the permissions they actually need.

---

## Step 1: Create a Group

```bash
sudo groupadd devops_team
```

### Explanation

A group allows multiple users to share common permissions.

Example:

```
devops_team
├── Alice
├── Bob
└── Charlie
```

Instead of assigning permissions to every user separately, permissions can be assigned once to the group.

---

## Step 2: Create a User

```bash
sudo adduser devops_user
```

or

```bash
sudo useradd -m -s /bin/bash devops_user
```

### Explanation

This creates a new Linux user.

Options used:

- `-m` → Create a home directory
- `-s` → Assign Bash as the default shell

---

## Step 3: Add User to Group

```bash
sudo usermod -aG devops_team devops_user
```

### Explanation

- `-a` → Append existing groups
- `-G` → Secondary groups

Without `-a`, existing groups may be removed accidentally.

---

## Step 4: Set Password

```bash
sudo passwd devops_user
```

This enables the user to log in.

---

## Step 5: Grant Sudo Access

```bash
sudo usermod -aG sudo devops_user
```

### Why?

The **sudo** group allows administrative operations without logging in as root.

---

## Step 6: Restrict SSH Login

Edit:

```bash
sudo nano /etc/ssh/sshd_config
```

Example:

```text
AllowUsers ubuntu devops_user
```

or

```text
DenyUsers guest testuser
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

---

## Verification

```bash
groups devops_user
```

Expected:

```
devops_user : devops_user devops_team sudo
```

---

## Important Notes

- Never work directly as root.
- Prefer groups over individual permissions.
- Restrict SSH access whenever possible.

---

# 2. File & Directory Permissions

## Objective

Create a workspace and configure secure file permissions.

---

## Why?

Linux controls access using permissions.

There are three categories:

- Owner
- Group
- Others

Each category can have:

- Read (r)
- Write (w)
- Execute (x)

---

## Step 1: Create Workspace

```bash
sudo mkdir /devops_workspace
```

---

## Step 2: Create File

```bash
sudo touch /devops_workspace/project_notes.txt
```

---

## Step 3: Assign Ownership

```bash
sudo chown devops_user:devops_team /devops_workspace/project_notes.txt
```

---

## Step 4: Configure Permissions

```bash
chmod 640 /devops_workspace/project_notes.txt
```

Permission breakdown:

```
640

Owner  -> 6 -> Read + Write
Group  -> 4 -> Read
Others -> 0 -> No Access
```

---

## Verify

```bash
ls -l /devops_workspace
```

Expected:

```
-rw-r----- project_notes.txt
```

---

## Important Notes

Avoid using:

```bash
chmod 777
```

This gives everyone full access and is considered insecure.

---

# 3. Log Analysis using grep, awk and sed

## Objective

Analyze production logs to identify issues and sanitize sensitive information.

---

## Why?

Logs help engineers:

- Debug applications
- Detect failures
- Monitor server health
- Perform security audits

---

## Step 1: Download Log File

```bash
wget https://raw.githubusercontent.com/logpai/loghub/master/Linux/Linux_2k.log
```

---

## Step 2: Find Errors

```bash
grep -i error Linux_2k.log
```

### Explanation

- grep searches text.
- `-i` ignores uppercase/lowercase differences.

---

## Step 3: Extract Information

```bash
awk '{print $1,$2,$3}' Linux_2k.log
```

### Explanation

AWK processes structured text column by column.

Useful for extracting timestamps, usernames, process IDs, and other fields.

---

## Step 4: Hide IP Addresses

```bash
sed -E 's/[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/[REDACTED]/g' Linux_2k.log > sanitized.log
```

### Explanation

Sensitive information should never appear in shared logs.

This command replaces all IPv4 addresses with:

```
[REDACTED]
```

---

## Step 5: Find Most Common Log Entries

```bash
sort Linux_2k.log | uniq -c | sort -nr | head -10
```

### Explanation

Pipeline:

- sort → Arrange identical lines together
- uniq -c → Count duplicates
- sort -nr → Highest count first
- head → Display top 10

---

## Important Notes

Always sanitize logs before uploading them publicly.

---

# 4. Volume Management

## Objective

Create and mount a storage volume.

---

## Why?

Linux treats storage devices separately from directories.

A disk becomes usable only after:

1. Formatting
2. Mounting

---

## Real World Example

```
New SSD

↓

Format

↓

Create Filesystem

↓

Mount

↓

Accessible through a directory
```

---

## Why use a Loop Device?

Most students don't have an extra hard drive.

A loop device allows a normal file to behave like a disk.

---

## Step 1: Create Mount Point

```bash
sudo mkdir -p /mnt/devops_data
```

---

## Step 2: Create Virtual Disk

```bash
sudo dd if=/dev/zero of=/tmp/devops_volume.img bs=1M count=100
```

Creates a 100 MB disk image.

---

## Step 3: Format

```bash
sudo mkfs.ext4 /tmp/devops_volume.img
```

Creates an EXT4 filesystem.

---

## Step 4: Mount

```bash
sudo mount -o loop /tmp/devops_volume.img /mnt/devops_data
```

Now the mounted filesystem is accessible through:

```
/mnt/devops_data
```

---

## Verify

```bash
df -h
```

and

```bash
mount | grep devops_data
```

---

## Unmount

```bash
sudo umount /mnt/devops_data
```

---

## Important Notes

Formatting erases data.

Only format a new disk or one whose data you intentionally want to remove.

---

# 5. Process Management

## Objective

Create, monitor and terminate processes.

---

## Why?

Every running application is a process.

System administrators monitor:

- CPU usage
- Memory usage
- Background services
- Hung applications

---

## Start Background Process

```bash
ping google.com > ping_test.log &
```

The `&` symbol runs the command in the background.

---

## Monitor

```bash
ps aux | grep ping
```

```bash
top
```

```bash
htop
```

---

## Kill Process

```bash
kill PID
```

or

```bash
pkill ping
```

---

## Verify

```bash
ps aux | grep ping
```

---

## Important Notes

Use `kill` before using `kill -9`. A normal termination gives the application a chance to clean up properly.

---

# 6. Backup Automation using Shell Script

## Objective

Automate backups using Bash and Cron.

---

## Why?

Automation eliminates repetitive manual work and reduces human error.

Backups are one of the most common automated tasks in DevOps.

---

## Create Backup Directory

```bash
sudo mkdir /backups
```

---

## Backup Script

```bash
#!/bin/bash

SOURCE="/devops_workspace"
DEST="/backups"

FILE="backup_$(date +%F).tar.gz"

mkdir -p "$DEST"

tar -czf "$DEST/$FILE" "$SOURCE"

echo -e "\e[32mBackup completed successfully!\e[0m"
```

---

## Explanation

- `tar` creates an archive.
- `-c` creates a new archive.
- `-z` compresses using gzip.
- `-f` specifies the filename.

---

## Make Executable

```bash
chmod +x backup_workspace.sh
```

---

## Run

```bash
./backup_workspace.sh
```

---

## Schedule with Cron

```bash
crontab -e
```

Example:

```cron
0 2 * * * /home/<username>/backup_workspace.sh
```

Runs every day at **2:00 AM**.

---

## Verify

```bash
crontab -l
```

---

## Important Notes

Always test your script manually before scheduling it in Cron.

---

# 7. Bonus Tasks

## Top 5 Log Entries

```bash
sort Linux_2k.log | uniq -c | sort -nr | head -5
```

---

## Files Modified in Last 7 Days

```bash
find / -type f -mtime -7
```

---

## Extract ERROR and WARNING Logs

```bash
grep -Ei "error|warning" Linux_2k.log
```

---

# Key Linux Commands Used

| Command | Purpose |
|----------|---------|
| useradd / adduser | Create users |
| groupadd | Create groups |
| usermod | Modify user groups |
| passwd | Set password |
| chmod | Change permissions |
| chown | Change ownership |
| grep | Search text |
| awk | Process structured text |
| sed | Edit text |
| sort | Sort lines |
| uniq | Remove/count duplicates |
| mount | Mount filesystem |
| umount | Unmount filesystem |
| df | Display disk usage |
| ps | Show running processes |
| top / htop | Monitor processes |
| kill | Stop a process |
| tar | Create archives |
| cron | Schedule automation |

---

# Conclusion

This assignment introduced essential Linux administration concepts used daily by DevOps Engineers. Through practical exercises, I learned how to:

- Manage users and groups securely.
- Configure Linux file ownership and permissions.
- Analyze system logs using `grep`, `awk`, and `sed`.
- Understand how storage volumes are formatted and mounted.
- Monitor and manage running processes.
- Automate backups using Bash scripting and Cron.

These skills form the foundation for more advanced DevOps topics such as Docker, Kubernetes, CI/CD pipelines, cloud infrastructure, and server automation.
