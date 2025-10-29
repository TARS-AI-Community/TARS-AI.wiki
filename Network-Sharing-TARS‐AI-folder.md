# Simple Samba Setup for Raspberry Pi (Guest Full Access)

This guide explains how to share a folder from your Raspberry Pi using Samba so that anyone on your local network can access it without a password and has full read/write permissions.

**Note:** The examples below use the user `tars`, but your Raspberry Pi username may be different. To check your username, you can look at your home folder name:

```bash
ls /home
```

Your username is the folder name listed there (usually the one you log in with). Replace `tars` with your username throughout this guide.

## Step 1: Install Samba

Run the following commands:

```bash
sudo apt update
sudo apt install samba -y
```

## Step 2: Prepare the Shared Folder

Make sure your folder exists and is writable. Replace `tars` with your Pi username if different:

```bash
sudo mkdir -p /home/tars/TARS-AI
sudo chown -R tars:tars /home/tars/TARS-AI
sudo chmod -R 0777 /home/tars/TARS-AI
```

## Step 3: Configure Samba

Edit the main Samba configuration file:

```bash
sudo nano /etc/samba/smb.conf
```

Scroll to the bottom and add this section (replace `tars` with your username if needed):

```ini
[TARS-AI]
path = /home/tars/TARS-AI
browseable = yes
writable = yes
guest ok = yes
create mask = 0777
directory mask = 0777
force user = tars
```

**Note:** `force user = tars` ensures all files are created as your Pi user, avoiding permission issues.

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`)

## Step 4: Restart Samba

```bash
sudo systemctl restart smbd
```

## Step 5: Test the Share

**On Windows:** Open File Explorer and type in the address bar:

```
\\[RASPBERRY_PI_IP]\TARS-AI
```

Replace `[RASPBERRY_PI_IP]` with your Pi's IP address (find it with `hostname -I`).

**On macOS:** In Finder, press `Cmd+K` and enter:

```
smb://[RASPBERRY_PI_IP]/TARS-AI
```

**On Linux:** Open your file manager and navigate to:

```
smb://[RASPBERRY_PI_IP]/TARS-AI
```

You should now be able to access, read, and write files without any password prompt!
