# Team Info

--- 

**Report Manager**: Hariharan S 
**Top lead in Chennai**: Balasubramanian C 
**Department**: KVM (Kernal-Based Virtual Machine)

--- 

## What is KVM?

KVM stands for Kernel-based Virtual Machine, which is an open-source virtualization technology built into the Linux kernel. It allows a Linux system to function as a hypervisor, enabling the creation and management of multiple isolated virtual machines (VMs) that can run different operating systems concurrently on the same physical hardware. Each VM runs as a normal Linux process with its own virtual hardware such as CPU, memory, network, and storage.

## Key points in KVM

 - **Integration with Linux Kernel**: KVM is part of the Linux kernel since version 2.6.20 and turns the Linux host into a type 1 hypervisor.
 - **Hardware Virtualization**: It leverages CPU hardware virtualization extensions (like Intel VT-x or AMD-V) to provide efficient virtualization.
 - **Performance and Security**: KVM offers near-native performance and inherits Linux’s security features, including SELinux.
 - **Flexibility**: Supports a wide range of guest operating systems such as Linux, Windows, BSD, Solaris, and more.
 - **Open Source**: It is free, mature, and widely used in cloud and enterprise environments.

### Diagram

```text 
+--------------------------------------------------+
|                Host Machine                      |
|                                                  |
|  +---------------------------------------------+ |
|  |              Linux Kernel                   | | 
|  |  +-----------+   +------------------------+ | |
|  |  | KVM Module|   | Virtualization Drivers | | |
|  |  +-----------+   +------------------------+ | |
|  +---------------------------------------------+ |
|                                                  |
|  +-----------------+   +---------------------+   |
|  | Virtual Machine |   | Virtual Machine     |   |
|  | (Guest OS 1)    |   | (Guest OS 2)        |   |
|  | +------------+  |   | +-----------------+ |   |
|  | | Virt. CPU  |  |   | | Virt. CPU       | |   |
|  | | Virt. RAM  |  |   | | Virt. RAM       | |   |
|  | | Virt. Disk |  |   | | Virt. Disk      | |   |
|  | +------------+  |   | +-----------------+ |   |
|  +-----------------+   +---------------------+   |
+--------------------------------------------------+
```

#### Explanation:
 - The Host Machine runs a Linux operating system with the KVM module integrated into its kernel.
 - KVM turns the Linux kernel into a hypervisor by enabling it to manage multiple Virtual Machines (VMs).
 - Each VM contains its own guest operating system (Guest OS 1, Guest OS 2, etc.) and virtual hardware (CPU, RAM, Disk).
 - The Virtualization Drivers in Linux help facilitate the communication and resource allocation between the host and the VMs.

This diagram illustrates how KVM uses the Linux kernel to manage and run several isolated virtual machines on a single physical host
