---
layout: single
title: "Asterisk Installation and Setup"
date: 2026-01-03
classes: wide
tags:
  - asterisk
  - installation
  - beginner
---

# Installing Asterisk 22 from Source on Ubuntu Server 24.04 LTS

These notes are specifically for Asterisk 22 and are based on my experience setting up a clean, lightweight installation for practice and testing.

**Important caveats upfront:**
1. Always install in a normal user's home directory (e.g., `/home/user1`). Avoid WSL-mounted Windows paths like `/mnt/c/...` — they often lead to permission headaches and broken absolute paths. Also stay away from `/root/`.
2. While you can download files graphically if you prefer, this guide assumes a headless Ubuntu Server 24.04 LTS VM (running in WSL in my case) to keep the footprint minimal and easy to spin up repeatedly.
3. WSL has its own quirks compared to traditional hypervisors (VirtualBox, VMware, Hyper-V). Make sure your network is set to bridged/mirrored mode if you need external access.

## Building Asterisk from Source

1. Head over to `asterisk.org/downloads`, pick your desired version (I went with the latest LTS), and copy the direct download link from the button.

2. Download it with:
   ```bash
   wget [PASTE_URL_HERE]
   ```
   You'll end up with a `.tar.gz` file.

3. Extract it:
   ```bash
   tar -xzvf asterisk-22.x.x.tar.gz
   ```
   I renamed the folder to something simple like `Asterisk22`, but name it whatever makes sense to you.

4. `cd` into the extracted folder and follow the README.md (open it in your editor or just `cat README.md | less`).

   The usual sequence:
   
   a. Install missing dependencies the easy way:
      ```bash
      ./contrib/scripts/install_prereq install
      ```
   
   b. Run the configure script:
      ```bash
      ./configure
      ```
   
   c. (Optional but handy for beginners) Launch the menu to pick add-ons:
      ```bash
      make menuselect
      ```
      It's a nice curses-based GUI in the terminal.
   
   d. Compile everything:
      ```bash
      make
      ```
      Grab a coffee — it'll take a few minutes.
   
   e. Install it system-wide:
      ```bash
      make install
      ```
   
   f. Generate sample config files:
      ```bash
      make samples
      ```

## Setting Up Auto-Start on Boot

1. Copy the init script:
   ```bash
   sudo cp ./contrib/init.d/asterisk /etc/init.d/asterisk
   ```

2. Edit `/etc/init.d/asterisk` and replace the placeholder variables (the ones in `__ALL_CAPS__`):
   - `DAEMON` → path to the asterisk binary (find it with `type asterisk`)
   - `ASTVARRUNDIR=/var/run/asterisk`
   - `ASTETCDIR=/etc/asterisk`

3. **Security note:** Never run Asterisk as root in production!

   a. Create a dedicated user:
      ```bash
      sudo useradd -d /var/lib/asterisk asterisk
      ```
   
   b. Fix ownership on the directories Asterisk needs:
      ```bash
      sudo chown -R asterisk:asterisk /var/spool/asterisk /var/lib/asterisk /var/run/asterisk
      ```
   
   c. Verify the user exists:
      ```bash
      grep asterisk /etc/passwd
      ```

4. Copy the helper config file:
   ```bash
   sudo cp ./contrib/init.d/etc_default_asterisk /etc/default/asterisk
   ```

5. Edit `/etc/default/asterisk` and uncomment the lines that set `AST_USER="asterisk"` and `AST_GROUP="asterisk"` so it runs as our new non-root user.

6. Enable and start the service:
   - On modern systemd systems (like Ubuntu 24.04):
     ```bash
     sudo systemctl enable asterisk
     sudo systemctl start asterisk
     ```
   - On older SysV systems:
     ```bash
     sudo update-rc.d asterisk defaults
     ```

   You can always manually control it with:
   ```bash
   sudo /etc/init.d/asterisk start|stop|restart
   ```

7. Verify everything is running correctly:
   ```bash
   ps aux | grep asterisk
   ```
   You should see the process running as the `asterisk` user and group (look for `-U asterisk -G asterisk` in the command line).

That's it! You now have a clean Asterisk 22 installation built from source, running as a non-root user and starting automatically on boot. Perfect for labbing, testing, or lightweight production use.
