*This project has been created as part of the 42 curriculum by samardou.*

# Born2beRoot

## Description

Born2beRoot is a system administration project from the 42 curriculum. The objective of this project is to learn the basics of Linux system administration by setting up and securing a virtual machine.

The project focuses on installing a Linux operating system, configuring users and permissions, applying security rules, setting up services, and understanding how different system components work together.

This project was done using Debian and helped me better understand how a Linux system is structured and managed.

## Instructions

### Requirements

* VirtualBox
* Debian ISO image

### Installation

1. Create a virtual machine using VirtualBox.
2. Install Debian on the virtual machine.
3. Configure disk partitioning (LVM, encrypted partitions) during the installation.
4. Create a non-root user and configure sudo privileges.
5. Set up SSH and firewall rules (UFW).
6. Apply security policies (AppArmor) as required by the project.
7. Install necessary services and scripts for monitoring.

### Usage

* Start the virtual machine.
* Connect using SSH:

  ```bash
  ssh samardou@<ip_address> -p <port>
  ```
* Monitoring scripts run automatically using cron.

---

## Project Design Choices

### Operating System

* **Debian (chosen)**: stable, lightweight, large community support.
* **Rocky Linux**: enterprise-oriented, heavier, powerful security defaults.

### Security

* **AppArmor (Debian)**: profile-based, easier to manage.
* **SELinux (Rocky Linux)**: granular and powerful, more complex.

### Firewall

* **UFW (Debian)**: simple and easy to configure.
* **firewalld (Rocky Linux)**: flexible, zone-based.

### Virtualization

* **VirtualBox**: cross-platform, widely used, simple network/storage configuration.
* **UTM**: simple interface, macOS-focused, limited features.

---

## Resources

* [Debian Official Documentation](https://www.debian.org/doc/)
* [Rocky Linux Documentation](https://docs.rockylinux.org/)
* [Linux LVM HOWTO](https://tldp.org/HOWTO/LVM-HOWTO/)
* [AppArmor Wiki](https://wiki.ubuntu.com/AppArmor)
* [SELinux Project](https://selinuxproject.org/)
* [Cron Manual Page](https://man7.org/linux/man-pages/man5/crontab.5.html)
* Online tutorials, forum discussions, and official guides were also used for understanding installation, security policies, and monitoring scripts.

### AI Usage

AI tools were used to clarify Linux commands and concepts; all configuration, installation, and testing were performed manually.

---

## Additional Information

* **Partitioning**: LVM setup for root, home, var, tmp; sensitive data encrypted.
* **User Management**: non-root user, sudo privileges, root account secured.
* **Services Installed**: SSH, firewall, monitoring scripts.
* **Monitoring**: CPU, RAM, disk, network, LVM, and user logins tracked using cron.

This README includes all required information while keeping it clear and concise for readers.

