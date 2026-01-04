---
layout: single
title: "Notes for Asterisk Installation"
date: 2026-01-03
classes: wide
tags:
  - asterisk
  - installation
---

# Notes for installation

1.  These notes are valid for asterisk 22
2.  Install only in the home directory of Linux (e.g. `/home/user1`), do not use the WSL `/mnt/c/...` as this can cause permission and absolute path issues. Take care not to use `/root/`.
3.  Some of the steps, such as the download, can be done graphically like through a web browser, but for the purpose of having a smaller footprint that's very easy to spin up for practice purposes, this guide is done in a headless Ubuntu Server 24.04-LTS VM running in WSL.
4.  WSL presents a different set of challenges from hypervisors like VirtualBox, VMWare or HyperV. Ensure that network configuration for the hypervisor is bridged or mirrored.

# Building Asterisk from Sourcecode

1.  Find a desired version of Asterisk from `asterisk.org/downloads` and copy the link to the file. I copied the link from the download button for the latest LTS version of asterisk.
2.  Run `wget [URL]`, replacing `[URL]` with the copied download link. This should result in a downloaded compressed archive file (.tar.gz).
3.  Decompress and extract the archive to the desired directory using `tar -xzvf [Archive file name] Asterisk22`. You may choose to name the folder whatever you wish instead of Asterisk22.
4.  Follow the instructions in the readme file, either by opening README.md in a browser or your favourite text editor: `nano README.md | more`.
    1.  Install the dependencies that you will inevitably be missing using `./contrib/scripts/install_prereq install`
    2.  Run the configure script `./configure`
    3.  Running `make menuselect` is basically optional for new learners. It allows for the setup of add-on modules for asterisk from a web terminal GUI menu.
    4.  Run `make` and wait a few minutes for it to work it's magic and compile Asterisk objects.
    5.  Run `make install` to finalize the installation to the system.
    6.  Run `make samples` to generate template config files and scripts for use in configuring your new Asterisk instance.

# Creating the autorun / boot script:

1.  Copy the distro-specific script from `./contrib/init.d` to `/etc/init.d/asterisk` (names the script asterisk, it is a POSIX .sh file)
    
2.  Variables values named `__LIKE__THIS__` are placeholders, replace them with proper values:
    
    1.  The asterisk daemon can be got from `type asterisk` and then placed into `DAEMON`
    2.  `ASTVARRUNDIR=/var/run/asterisk`
    3.  `ASTETCDIR=/etc/asterisk`
3.  **Do not leave the startup script running as root** in a production environment.
    
    1.  Create a new user to write files and run the asterisk process: `useradd -d /var/lib/asterisk asterisk`
    2.  Edit the user privileges to change ownership of required asterisk directories and subdirectories `chmod -R asterisk /var/spool/asterisk /var/lib/asterisk /var/run/asterisk`
    3.  User creation can be verified by checking the password file `cat /etc/passwd`
4.  The boot script calls on another script for some configuration on Asterisk startup. A sample of this specially called config script can be found in the `./contrib/init.d` directory, and should be copied according to its namesake like so: `cp ./contrib/init.d/etc_default_asterisk /etc/default/asterisk`.
    
5.  With our new config script in `etc`, we now edit it using any text editor such as nano or vim to uncomment the lines in the header which allow the script to be run as the user and group 'asterisk'.
    
6.  Set the script to autorun on system boot using `systemctl start asterisk` for modern systems, or `update-rc.d asterisk defaults` on legacy systems.
    
    1.  The script can be manually controlled using `/etc/init.d/asterisk start|stop|restart`
7.  Check that the configurations done so far have been done correctly using `ps aux` or (less easily) `top`. Running `ps aux` should show that Asterisk is being run by the asterisk user and asterisk group (-U asterisk -G asterisk).