---
title: Operating System
---



# **1. What is an Operating System (OS)?**

Before understanding Linux, first understand an Operating System.

**Definition:** An Operating System is system software that manages computer hardware and software resources and provides an interface between the user and computer hardware.

### **Real-life analogy: Restaurant manager 🍽️**

Imagine a restaurant:

- Customer = User
    
- Waiter = Application
    
- Kitchen equipment = Hardware
    
- Restaurant manager = Operating System
    

When a customer orders food:

1. Customer tells the waiter what they want.
    
2. Waiter communicates the order to the kitchen.
    
3. Kitchen prepares the food.
    
4. Manager coordinates everything.
    
5. Customer receives the food.
    

Similarly, when you open a browser:

1. You click the browser icon.
    
2. Operating System receives your request.
    
3. OS allocates CPU and RAM.
    
4. OS communicates with storage and other hardware.
    
5. Browser opens.
    

**In simple words:** OS is the manager of your computer. It makes sure everything works together.

### **Main responsibilities of an OS**

|Responsibility|What it does|Real-life analogy|
|---|---|---|
|Process Management|Manages running programs|Manager assigns tasks|
|Memory Management|Manages RAM|Allocating tables|
|File Management|Organizes files|Filing cabinet|
|Device Management|Controls hardware|Managing kitchen equipment|
|Security|Controls access|Security guard|
|User Interface|Allows interaction|Reception desk|
|Networking|Manages network communication|Telephone operator|

# **2. What is Linux?**

**Definition:** Linux is an open-source, Unix-like operating system kernel that manages computer hardware and provides essential services to software.

Wait! One important thing:

Technically, Linux is a **kernel**, not a complete operating system by itself.

### **Real-life analogy: Car engine 🚗**

Imagine a car:

- Engine = Linux Kernel
    
- Steering wheel = User Interface
    
- Fuel system = System utilities
    
- Other components = Applications and libraries
    
- Complete car = Linux Distribution
    

The engine is essential, but an engine alone is not a complete car.

Similarly, Linux kernel + system utilities + libraries + applications = A usable Linux operating system.

[GitHub - Awskranthi/Linux-: Linux -notes · GitHub](https://images.openai.com/static-rsc-4/CEXlIoaPW5l_0UOxPArPe2H-k78nD8RmP1T4f2crPGvHgjMtO6ZTaYpxlFf_yc3RvJETwtraX6vEo9Se8-S0goTwMIprv-mRcwvjr8xvXpPB5NfN1yfpE5ySiB9B3vLT2YfqfX0UpyMAN4_yARplvdEXf_its6o6dZF8Q-nvILs?purpose=inline)

[github.com](https://github.com/Awskranthi/Linux-?utm_source=chatgpt.com)

### **Why is Linux popular?**

1. **Open Source:** Its source code is publicly available.
    
2. **Free:** Most Linux distributions can be used without paying licensing fees.
    
3. **Secure:** Provides permissions, ownership, isolation and other security mechanisms.
    
4. **Customizable:** Users can modify many parts of the system.
    
5. **Stable:** Widely used for systems requiring reliability.
    
6. **Lightweight:** Some distributions can run on low-resource computers.
    
7. **Multiuser:** Multiple users can use system resources with separate accounts.
    
8. **Multitasking:** Multiple processes can run at the same time.
    

# **3. What is a Kernel?**

**Definition:** The kernel is the core component of an operating system that manages communication between software and hardware.

### **Real-life analogy: Restaurant head chef 👨‍🍳**

Imagine a restaurant:

- Customer = User
    
- Waiter = Application
    
- Head chef = Kernel
    
- Kitchen equipment = Hardware
    

The waiter doesn't directly control every kitchen machine.

The head chef coordinates the kitchen and decides how resources are used.

Similarly, applications don't normally access hardware directly. They request services through the OS and kernel interfaces.

### **Major responsibilities of the Linux kernel**

|Component|Responsibility|
|---|---|
|Process Management|Creates, schedules and terminates processes|
|Memory Management|Allocates and manages memory|
|Device Drivers|Communicates with hardware|
|File Systems|Provides file-system support|
|Networking|Handles network communication|
|Security|Enforces access-control mechanisms|

### **Kernel architecture**

Two common architectural concepts:

**1. Monolithic Kernel**

Most core operating-system services run in kernel space.

Example: Linux.

**2. Microkernel**

Only essential services run in kernel space; other services run separately in user space.

Examples: MINIX 3, QNX.

# **4. What is Open Source?**

**Definition:** Open-source software is software whose source code is available under a license that allows people to use, inspect, modify and redistribute it according to the license terms.

### **Real-life analogy: Open recipe 🍕**

Imagine a pizza recipe.

**Closed-source:**  
A restaurant gives you pizza but hides its recipe. You cannot inspect how it is prepared.

**Open-source:**  
A chef publishes the recipe. You can:

- Read it.
    
- Understand it.
    
- Modify it.
    
- Improve it.
    
- Share your modified recipe under the license conditions.
    

Linux follows this open-source philosophy.

### **Important terms**

|Term|Meaning|
|---|---|
|Source Code|Human-readable program instructions|
|Proprietary Software|Software controlled under restrictive licensing|
|Open Source|Software available under an open-source license|
|GPL|GNU General Public License|
|Modification|Changing existing source code|
|Distribution|Sharing software with others|

Linux kernel is primarily licensed under GPL-2.0-only.

# **5. Linux vs Windows**

[Qual é a melhor tela do neofetch? - Linux - Diolinux Plus](https://images.openai.com/static-rsc-4/_Y7JMkavkFVmiaAMw0CCVnFcjF9TdxRn72yzkTrWRnt4ZlYItDai0tnjlx7p6nUx5PI95i9oWIT262jm6thyOLtLm40g1NnybkFBRxuUvAFp0n4khwcJJiZvwUjyawW6dA8Ntwl2A40_mkJTmVDrPl1POcW2PvqZ3K647RIoIJw?purpose=inline)

**Linux**

[Introduction to Windows 11 - SCS Computing Facilities - Carnegie Mellon University](https://images.openai.com/static-rsc-4/T9ICMSZaAxbWC6rNXnBL0p-U5pZc95s2-TAWvvyoKPnnEL-Z_xSa40Y2DVJQC46Cdpw6AXT9KCOEusRYHS8rGDX7c6ZaF2WbrguuFBvTmKk7POzESeZAT9WWe8Xp88Zn8QDhFoR16qir806uarnj1ziheFB-G5sAG6rt6S3csq8?purpose=inline)

**Windows**

|Feature|Linux|Windows|
|---|---|---|
|Source Code|Open source|Proprietary|
|Customization|Highly customizable|Comparatively limited|
|Terminal|Very powerful|PowerShell, CMD|
|Security|Strong permission model|Strong security features|
|Cost|Mostly free distributions|Licensing varies|
|Usage|Servers, security, desktops|Desktop, gaming, business|
|File Systems|ext4, Btrfs, XFS etc.|NTFS, FAT32, exFAT|
|Software|Package managers|Installers, Store, package managers|

**Important:** Linux is not automatically secure, and Windows is not automatically insecure. Security depends on configuration, updates, permissions and user behavior.

# **6. What is a Linux Distribution (Distro)?**

**Definition:** A Linux distribution is a complete operating system built around the Linux kernel, together with system utilities, libraries, package management and other software.

### **Real-life analogy: Different types of restaurants**

Imagine Linux kernel is a basic cooking engine.

Different restaurants use that same engine but offer different menus, services and experiences.

Similarly, different Linux distributions use the Linux kernel but provide different software, interfaces and configurations.

[Ubuntu 20.04 LTS arrives](https://images.openai.com/static-rsc-4/olwdS2t83QRMOEN-FO7ZAnIoVA3PAZx752Zv7IY6nEg7XVciCVAz99EXMRmzjQ4B39X7mDnGtnWvS7ld5EpT6qseneOpCzYWmdGIgmBriH_8IXP72_CEaohsMaJdu5TpX_U8YiGJ6HclhYV28IpNjiANEgySxOKWRngs_bebblE?purpose=inline)

[File:Arch Linux screenshot, 12.06.2024.png - Wikimedia Commons](https://images.openai.com/static-rsc-4/mZ9_sAxgLnTXXl24YXCVjb9muZb2qsYhss56nvsf-ePjqMzqId9vVbq0cT-F19mzUMPZ7NjQj2FSBb6Y6kTXUvjKlmv1F-JOOAnEtRnoeClctyi5Wj4ZY-9CJGjCBkLL-ADl1OWGyI_VnvtRI3gQ8ziGNgf5xkWE2wOuXjrg0tQ?purpose=inline)

[File:Kali 2020.4.png - Wikimedia Commons](https://images.openai.com/static-rsc-4/a-t72tMgxA9n3mgIJ2_eLQbeOJ1capYKOQ_woacyDAc2XKKjWrsSpQqDWiypMYe84JRsVDZNwQOqDTcRk8INQoZ6xBwe9ogPGOrfponJUiH0OJGY9LJVlS-Yb3hcatRhOeoDKtx4YLT9WhqJG3Z5wYXj4fWmlrPQrMAAZfVgsAs?purpose=inline)

8

### **Popular Linux distributions**

|Distribution|Main purpose|
|---|---|
|Ubuntu|Beginners, desktop, servers|
|Debian|Stability and servers|
|Arch Linux|Customization and learning|
|Kali Linux|Penetration testing|
|Fedora|Modern technologies|
|Linux Mint|Beginner-friendly desktop|
|Parrot OS|Security and privacy|

### **Linux distribution family tree**

**Linux Kernel**

**Debian Family**

Ubuntu, Kali, Mint

**Red Hat Family**

Fedora, RHEL

**Independent**

Arch, openSUSE

# **7. Linux vs UNIX**

**UNIX** is a family of operating systems that originated in the 1970s.

Linux was created as a Unix-like kernel, inspired by UNIX design principles.

|UNIX|Linux|
|---|---|
|Originated in 1970s|Kernel created in 1991|
|Often proprietary or certified UNIX systems|Open-source kernel|
|Examples: AIX, HP-UX|Examples: Arch, Ubuntu, Debian|
|Unix-like design principles|Unix-like design principles|

**Remember:** Linux is Unix-like, but Linux is not UNIX itself.

# **8. History of Linux**

[Почему корпорации зарабатывают миллиарды на «бесплатном» коде. История Open source / Хабр](https://images.openai.com/static-rsc-4/klmopqUs1FjZDYlqJSmf85K7LQ72XcNy2DBjmnu-Jc7q9lKUnhTp7P9-aKfc7qJ7xVty6kQjrsyjwqNw1T_5unnnKoeNtDjd1ZUfnlPlOks0Z6wYQdCNQxomphsYyG9KsjwxcLTi5OhSsSA--ncJfAULcBpn7h-oOpkuWvznFgE?purpose=inline)

[habr.com](https://habr.com/ru/companies/timeweb/articles/960686/?utm_source=chatgpt.com)

Important historical events:

|Year|Event|
|---|---|
|1969|UNIX development began at Bell Labs|
|1983|GNU Project started by Richard Stallman|
|1991|Linus Torvalds announced Linux kernel|
|1992|Linux kernel adopted GPL licensing|
|1993|Debian and Slackware started|
|1994|Linux kernel 1.0 released|
|2004|Ubuntu first released|

### **Who created Linux?**

**Linus Torvalds** created the Linux kernel in 1991.

### **Who created GNU?**

**Richard Stallman** started the GNU Project in 1983.

GNU developed free software tools and utilities that helped create complete GNU/Linux systems.

# **9. Why Linux is important in Cybersecurity**

This is where things become interesting, bro. 🔐

Linux is heavily used in cybersecurity because it provides powerful tools and control over system operations.

[Learn How to Use Linux for Cybersecurity - From Absolute Beginner to Advanced](https://images.openai.com/static-rsc-4/BXy6XdSHxD6XgWDplBbpWKQf0zUprkkhKLQzM_tkHAbXjVM8yRSvQR2yMrlapjxtdgkv7i_zlncOLdstJi0p6dD_07G-rlfJHLrhBZ32xjTQ9G7ewMG9yryZ8Potbrq3S0ml37fNHMSmvtkhQv7q3BWDYcLulwT33etDvzovnag?purpose=inline)

[Install Wireshark on Ubuntu](https://images.openai.com/static-rsc-4/SRsA5OswEcfWmnTcicA9g5LUjmAx2z48UxYUKQBr0vJZkgwiAap1zY8QabmOvEg2WLFN2VMYRZDYcXcDRNpTwanbzk3oE6WDiWSbDrbPw2meTnXSbULISpnKP0RHoccsOkmIn9Oq8EdkNjqCFapx5NrpsUGl1G5mjSL3dlxVOPo?purpose=inline)

[Escanear puertos con Nmap - Listado de comandos Nmap](https://images.openai.com/static-rsc-4/QpxmJmQao-1066qDhzlVj_PcCYFLW8FDAB1UB_DXhpJ8zy3FQ8T0uCqOQw4KQQWMI3vLttiQKtLPCpzs2zMMVtFgHmTDReFj33plDta7_FpVvN0pgN33eF9QoGP1q_9pSR39_TJQVQM5mEyZ2ad8mXs6Wg4dV73UQuB3pG1RKDs?purpose=inline)

9

### **Applications in cybersecurity**

|Area|Linux usage|
|---|---|
|Penetration Testing|Security testing using tools like Nmap|
|Network Analysis|Inspecting packets using Wireshark|
|Digital Forensics|Investigating files and system evidence|
|Incident Response|Analyzing logs and processes|
|Ethical Hacking|Testing system security|
|Server Security|Hardening Linux servers|
|Malware Analysis|Studying suspicious programs in isolated labs|
|Cloud Security|Securing Linux-based cloud infrastructure|

### **Why cybersecurity professionals learn Linux**

1. Most server environments support Linux.
    
2. Many security tools are designed for Linux.
    
3. Linux provides detailed control over permissions.
    
4. Its command-line interface supports automation.
    
5. Logs and system processes can be inspected.
    
6. Networking tools are easily accessible.
    

# **10. Basic Linux terminology**

These are the words you must understand before learning Linux commands.

|Term|Easy meaning|Analogy|
|---|---|---|
|Terminal|Text-based interface for entering commands|Reception counter|
|Shell|Program that interprets commands|Translator|
|CLI|Command Line Interface|Text conversation|
|GUI|Graphical User Interface|Visual dashboard|
|Root|Superuser account|Building owner|
|User|Account that accesses the system|Resident|
|File System|Method of organizing files|Filing system|
|Directory|Folder|Cupboard|
|Process|Running program|Employee doing a task|
|Daemon|Background service|Night security guard|
|Package Manager|Installs and manages software|Shopping manager|
|Repository|Software collection|Software warehouse|
|Permission|Defines allowed actions|Access card|

# **11. How Linux works – Complete basic flow**

Let's understand what happens when you execute a command.

Suppose you enter:

```
ls
```

This command lists files and directories.

**1. User**

Enters `ls`

**2. Shell**

Interprets the command and runs the program

**3. Kernel**

Provides required system services and access

**4. Hardware**

Storage and other resources as needed

**5. Output**

Files and directories appear on screen

# **12. Practical Linux commands – Introduction**

Try these commands on your Arch Linux system.

|Command|Purpose|
|---|---|
|`whoami`|Shows current username|
|`uname`|Shows kernel information|
|`uname -a`|Shows detailed system information|
|`hostname`|Displays system hostname|
|`pwd`|Shows current directory|
|`ls`|Lists files|
|`date`|Displays date and time|
|`cal`|Displays calendar (if installed)|
|`clear`|Clears terminal|
|`history`|Shows previously executed commands|
|`id`|Displays user and group IDs|
|`uptime`|Shows system uptime|
|`free -h`|Shows RAM usage|
|`df -h`|Shows disk space|
|`lscpu`|Displays CPU information|

**Try this practical exercise:**

```
whoami
hostname
uname -a
pwd
ls
id
uptime
free -h
df -h
lscpu
```

Observe the output of every command. Don't just execute them blindly.

# **13. Quick revision – What did we learn?**

|Question|Answer|
|---|---|
|What is an OS?|Software that manages hardware and software resources|
|What is Linux?|Open-source, Unix-like kernel|
|Who created Linux?|Linus Torvalds|
|When was Linux created?|1991|
|What is a kernel?|Core component of an OS|
|What is a distro?|Complete OS built around a kernel|
|What is open source?|Source code available under an open-source license|
|What is UNIX?|An operating-system family|
|What is CLI?|Command Line Interface|
|What is GUI?|Graphical User Interface|
|What is root?|Superuser account|
|Why Linux in cybersecurity?|Powerful control, tools, automation and system visibility|

