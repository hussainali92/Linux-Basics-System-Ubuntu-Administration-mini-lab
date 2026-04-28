# Linux System Administration and Troubleshooting Lab

## Overview
This lab demonstrates practical Linux system administration and support tasks in an Ubuntu environment.  
The project focuses on user and group management, shared folder permissions, delegated sudo access, service management, SSH access, log review, and basic network troubleshooting.

## Lab Objectives
- Create and manage Linux users and groups
- Configure shared directories and file permissions
- Test access control between different users
- Apply limited sudo delegation for Help Desk tasks
- Install and manage services such as SSH and Nginx
- Review logs using journalctl and auth logs
- Test local and external network connectivity
- Validate SSH login and session activity

## Environment
- OS: Ubuntu
- Platform: Virtual Machine
- Tools used: systemctl, journalctl, ssh, ss, ping, apt

## Tasks Performed

### 1. User and Group Administration
- Created users: ahmad, sara, lina
- Created groups: helpdesk, developers, hr
- Assigned each user to the appropriate group
- Verified membership using `id` and `getent group`

### 2. Shared Folder Permissions
- Created shared folders under `/srv/shared/`
- Assigned ownership and group-based permissions
- Verified that the helpdesk user could access the correct folder
- Verified that unauthorized access to the HR folder was denied

### 3. Sudo Delegation
- Created a custom sudoers rule in `/etc/sudoers.d/helpdesk`
- Allowed the helpdesk user to run selected administrative commands
- Verified that approved commands worked
- Verified that unauthorized commands such as `sudo apt update` were denied

### 4. Service Management
- Verified SSH service status
- Installed and started Nginx
- Checked service status using `systemctl`
- Confirmed that the web service was running successfully

### 5. Networking and Connectivity
- Tested localhost communication
- Tested external connectivity using `ping 8.8.8.8`
- Tested DNS resolution using `ping google.com`
- Reviewed listening ports using `ss -tulnp`

### 6. SSH Access and Logs
- Logged in locally using SSH with the helpdesk user
- Confirmed session activity using `whoami`
- Reviewed SSH-related logs using `journalctl`

## Screenshots
Screenshots for each task are available in the `screenshots` folder.

