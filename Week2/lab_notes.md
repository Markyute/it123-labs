# IT 123 - Week 2 Lab Notes
## Installing and Configuring Windows & Linux Virtual Machines in VirtualBox

**Students:** John Mark C. Idanan & Catlyn L. Ruiz

## Part 1 - Windows Server VM

We created a new VM named Windows_Server, set to Microsoft Windows / Windows Server 2022 (64-bit), and attached the evaluation ISO downloaded from Microsoft's Evaluation Center.

Settings we used:
- RAM: 4096 MB
- CPU: 2 cores
- Disk: 50 GB, VDI, dynamically allocated

During installation, we had to pick between "Standard Evaluation" and "Standard Evaluation (Desktop Experience)". We went with the Desktop Experience version since we knew Week 3's tasks needed Server Manager and Computer Management, which require a GUI. The plain "Standard Evaluation" option is a GUI-less Server Core install, which wouldn't work for that.

Like with Ubuntu, we made sure to uncheck "Proceed with Unattended Installation" so we could walk through the installer manually.

The install itself was mostly automatic (choose language, accept license, custom install, select the disk), then it asked us to set a password for the built-in Administrator account. This is the same situation as Ubuntu rejecting "admin": Windows Server also uses a fixed "Administrator" username that can't be changed at setup.

After it booted into the desktop, we confirmed networking was working via `ipconfig` in Command Prompt. We got 10.0.2.15 on NAT, the same subnet as our Ubuntu VM. We took a snapshot named "Clean Install – Windows Server" afterward.

## Part 2 - Ubuntu Server VM

We created a new VM in VirtualBox and named it Ubuntu_Server. It auto-detected Linux/Ubuntu as the type once we typed the name, which was convenient.

For the ISO, we first grabbed the wrong one. We accidentally downloaded Ubuntu Desktop instead of Server, and it also wasn't the 22.04 version the guide asked for (Ubuntu had already moved on to 26.04 as their latest LTS by the time we were doing this). We had to go back to ubuntu.com/download/server, click into "Previous releases," and grab the actual 22.04.5 LTS server ISO to match the lab guide.

We also had "Proceed with Unattended Installation" checked by default in the new VirtualBox wizard, which we had to uncheck. Otherwise it installs everything automatically in the background and you never get to see or interact with the installer screens, which defeats the point of the exercise.

Settings we used:
- RAM: 2048 MB
- CPU: 2 cores
- Disk: 30 GB, VDI, dynamically allocated (not pre-allocated)

### Installing Ubuntu Server

We went through the text-based installer (no mouse, all keyboard). A few notes:

- We picked English for language and keyboard, and left defaults for most screens.
- For storage, we used "entire disk" but had to manually uncheck "Set up this disk as an LVM group" since we didn't need that complexity.
- When we got to picking a username, we tried "admin" like the guide says, but Ubuntu rejected it. It turns out "admin" is a reserved system username on Ubuntu Server and can't be used. We went with "adminuser" instead.
- We made sure to check "Install OpenSSH server" during setup since later labs would probably need SSH access.
- We skipped Ubuntu Pro and all the optional server snaps (Kubernetes, Nextcloud, etc.) since none of that was needed here.

Installation took a while, mostly waiting on the "downloading and installing security updates" step. After reboot, we logged in as adminuser and confirmed things worked with a few terminal commands:

- `whoami` -> adminuser
- `hostname` -> ubuntu-server
- `ip addr` -> got 10.0.2.15 on enp0s3 (NAT)

We also checked that SSH was actually running with `sudo systemctl status ssh`. It came back "active (running)" on port 22, so that's confirmed working.

We took a snapshot afterward named "Clean Install – Ubuntu Server" so we have a clean rollback point before we mess anything up in later labs.

## Organizing and GitHub

We set up the it123-labs repo on GitHub, cloned it locally into Documents\it123-labs, and organized it into the VMs/ folder and the weekly folders (Week1/, Week2/).

We wrote these notes and copied over the screenshots we took along the way, then pushed everything with:

```
git add .
git commit -m "Week 2 - Windows and Ubuntu Server installation"
git push origin main
```

It went through fine on the first try. We also discovered that Git Bash gives a much nicer terminal than plain cmd (it shows the current branch right in the prompt), so we'll probably switch to using that going forward.

## VM Configuration Summary

| Setting | Windows_Server | Ubuntu_Server |
|---|---|---|
| RAM | 4096 MB | 2048 MB |
| CPU | 2 cores | 2 cores |
| Storage | 50 GB (VDI, dynamic) | 30 GB (VDI, dynamic) |
| Network | NAT, IPv4 10.0.2.15 | NAT, IPv4 10.0.2.15 |
| OS | Windows Server 2022 Standard Eval | Ubuntu Server 22.04.5 LTS |
| Extra | Desktop Experience (GUI) | OpenSSH, active on port 22 |

## Reflection

The username thing threw us off for a second since we didn't expect the Ubuntu installer to reject a value straight from the guide. We also spent more time than we expected just figuring out which Ubuntu ISO to actually download, since the "current" version has moved past what the lab was written for. The Windows Server edition choice (Desktop Experience vs Server Core) was another decision point we had to think through, since the guide doesn't spell that part out. Still, once we got through both installs, this made a lot more sense than we expected. We'd used VirtualBox before, so a lot of the concepts (RAM/CPU allocation, virtual disks) weren't new, just applying them to server installs instead of a desktop one this time.
