# Linux Basic - 1

### Boost Server Framework

The "Boost server framework" is not a single, well-defined framework. Instead, it refers to the use of the Boost C++ libraries, particularly Boost.Asio, for building server-side applications. Boost.Asio provides low-level networking and I/O capabilities, allowing developers to create custom server solutions tailored to specific needs. It's not a complete framework in the sense of providing high-level abstractions like web frameworks (e.g., Django, Rails), but rather a set of tools for building such frameworks or direct server implementations. 

### BMC Framework

A BMC (Baseboard Management Controller) chip is a specialized microcontroller embedded on the motherboard of servers and high-end computers. It's designed for remote monitoring and management of the system's hardware, even when the main operating system is offline or unresponsive. Think of it as a tiny, independent computer dedicated to managing the server's hardware. 


## WSL Enabling

### Modern Method (Windows 10 version 2004+ and Windows 11)

#### **Step 1: Open PowerShell as Administrator**
- Right-click the **Start menu** and select **Windows Terminal (Admin)** or **PowerShell (Admin)**
- Alternatively, press **Windows key**, type "PowerShell", right-click on **Windows PowerShell**, and select **Run as administrator**
- Click **Yes** on the User Account Control prompt

#### **Step 2: Install WSL with Single Command**
Run the following command in the administrator PowerShell window:
```
wsl --install
```

This single command will:
- Enable the WSL and Virtual Machine Platform features
- Download and install the latest Linux kernel
- Set WSL 2 as the default version
- Download and install Ubuntu Linux distribution (default)

#### **Step 3: Restart Your Computer**
After the installation completes, **restart your machine** for all changes to take effect.

#### **Step 4: Set Up Your Linux Distribution**
- After reboot, the Ubuntu setup process will start automatically
- You'll be prompted to create a **username** and **password** for your Linux environment
- This initial setup may take a few minutes as files decompress and install

### Manual Method (For Older Windows Versions)

If the `wsl --install` command doesn't work or you're on an older Windows build, follow these manual steps:

#### **Step 1: Enable WSL Feature**
In PowerShell as Administrator, run:
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

#### **Step 2: Enable Virtual Machine Platform**
Run this command:
```
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

#### **Step 3: Restart Your Computer**
Restart Windows to apply the enabled features.

#### **Step 4: Download Linux Kernel Update Package**
- Download the **WSL2 Linux kernel update package** from Microsoft's official website
- Double-click the downloaded file to install it
- Click **Next** and **Finish** to complete the installation

#### **Step 5: Set WSL 2 as Default**
Open PowerShell as Administrator and run:

```
```
wsl --set-default-version 2
```
```

#### **Step 6: Install a Linux Distribution**
- Open the **Microsoft Store**
- Search for your preferred Linux distribution (Ubuntu, Debian, Kali Linux, etc.)
- Click **Get** or **Install** to download the distribution
- Launch the distribution from the Start menu to complete setup

### Prerequisites

- **Windows 10**: Version 1903 or later with Build 18362 or higher
- **Windows 11**: Any version
- Administrator privileges on your computer
- At least 4GB of available disk space

### Verification

To verify WSL is working correctly:
1. Open **Windows Terminal** or **PowerShell**
2. Type `wsl --list --verbose` to see installed distributions[6]
3. Type `wsl` to enter your Linux environment

The modern `wsl --install` method is the **recommended approach** as it automates the entire process and ensures you get the latest WSL 2 version with optimal configuration.

## Why learn linux?

 - **Automation of repetitive tasks**: Linux facilitates the use of Bash scripting. Bash scripts automate tasks like file backups, program installations, and system maintenance
 - **Deeper understanding of computing**: Linux and Bash provide a deeper understanding of how the operating system works
 - **Command-line proficiency**: Linux enables the use of the command-line interface, a core IT skill.
 - **Reduced cost**: As an open-source solution, OpenBMC eliminates the need for expensive licensing fees associated with proprietary firmware. This significantly reduces a company's Total Cost of Ownership (TCO), allowing budgets to be reallocated toward development and innovation.
 - **Avoiding vendor lock-in**: By using an open platform, companies gain greater flexibility and ownership of their server management. This frees them from relying on a single vendor's specific firmware, which is a major advantage for large-scale enterprise deployments.
 - **Customization and control**: The open-source nature of OpenBMC allows companies to view, modify, and distribute the source code. This gives them unparalleled control to tailor the firmware to their exact hardware, security, and operational needs. This is critical for data centers and cloud providers like Cloudflare, which need to optimize for massive fleets of servers.
 - **Faster innovation**: Companies can accelerate their development cycle by leveraging the open source stack. They can fix bugs and add new features to the BMC firmware far more quickly than waiting for a proprietary vendor to release an update.

## Operating System

Operating System (OS) is an interface between hardware and user; it is responsible for the management and coordination of activities and the sharing of the resource of the system.


## Bash Scriptiing

**Bash scripting** is simply writing a collection of computer commands in a text file that your computer can run automatically. Think of it as creating a **recipe** that tells your computer exactly what steps to do, one after another.

### What is Bash?

**Bash** (short for "Bourne Again Shell") is like a **translator** between you and your computer's operating system. When you type commands in your computer's terminal (the black window with text), you're using Bash to communicate with your computer.

### What is a Bash Script?

A **Bash script** is a text file containing a list of commands that you would normally type one by one in the terminal. Instead of typing each command manually every time, you put them all in one file and run them together automatically.

### Simple Example

Here's what a basic Bash script looks like[2]:

```bash
#!/bin/bash
echo "Hello, World!"
echo "Today is:"
date
```

This script does three things:
1. **Line 1**: Tells the computer to use Bash to run this script
2. **Line 2**: Prints "Hello, World!" on the screen  
3. **Line 3**: Shows today's date

### Why Use Bash Scripts?

Bash scripting helps you **automate repetitive tasks**[2][7]. For example:
- **Backing up files** automatically every day
- **Installing multiple programs** at once
- **Organizing files** into folders
- **Running system maintenance** tasks

### How It Works

1. **Write**: Create a text file with your commands (usually ending in `.sh`)
2. **Save**: Give it a name like `my_script.sh`  
3. **Make executable**: Tell the computer it's allowed to run this file
4. **Run**: Execute the script and watch it perform all your commands automatically

