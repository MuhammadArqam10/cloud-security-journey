# Week 0: Setup

## Starting point
I came into this course with basic knowledge of Linux, Nmap, Wireshark, networking, protocols and how the web works. This week was about building a safe lab to practise in.

## What I built
- A virtual machine in VMware Workstation running Ubuntu Server 24.04.1 LTS. I downloaded the ISO from ubuntu.com and chose the LTS release because it gets security updates for years.
- A snapshot named "clean-with-ssh-server-2026-12-10", taken on 2026-12-10, so I can roll back if an experiment breaks the system.
- OpenSSH server, installed and listening on port 22 through ssh.socket (checked with systemctl status ssh.socket and ss -tln).
- This GitHub repo and an Obsidian vault for my notes.

## Problems I hit and how I solved them

### 1. VMware's Easy Install failed
**What I saw:** VMware could not use the Ubuntu Server ISO when I created the VM with the Easy Install option.

**Cause:** Probably Easy Install's automatic OS detection, which often fails with Ubuntu Server ISOs. I did not verify this.

**Fix:** I created the VM with the Custom option, chose "I will install the operating system later", and attached the ISO myself in the VM's CD/DVD settings.

### 2. The Done button was greyed out in the installer
**What I saw:** On the storage screen, Done could not be clicked.

**Cause:** The installer needs a filesystem mounted at / (the root) and a boot disk before it continues. My disk still held leftover partitions and an old LVM volume from the first failed attempt, and Reset did not remove them because it only undoes changes inside the installer.

**Fix:** I reformatted the virtual disk and used the guided "entire disk" option, which mounted / and let me continue. It was safe because it was a virtual disk.

## What I learned
- A VM lets me break things without risking my real computer.
- Installer errors usually explain themselves if I read the message at the top of the screen.
- A snapshot protects against mistakes and failures inside the VM, such as a broken configuration or an experiment that damages the operating system, because the VM can be rolled back to the saved state. It does not protect against the loss of the storage itself. The snapshot sits in the same VM files on the same disk, so if the disk fails or the VM files are corrupted, the snapshot is lost along with everything else. That is why a snapshot is not a backup.

## What confused me
systemctl status ssh showed inactive (dead) even though SSH was installed and enabled. I later found that Ubuntu uses socket activation: ssh.socket listens on port 22 and starts the real service only when someone connects.

## Next
Phase 1: Linux and networking.
