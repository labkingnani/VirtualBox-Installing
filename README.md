# VirtualBox-Installing
Installation of Oracle VM VirtualBox 7.2 on Ubuntu, including downloading and installing ReactOS, creating and configuring a virtual machine, completing the operating system installation, and troubleshooting common errors.
Copy everything below and paste directly into your GitHub `README.md` file.

# Installing Oracle VM VirtualBox 7.2 and ReactOS on Ubuntu

## Introduction

This guide explains how to install Oracle VM VirtualBox 7.2 on Ubuntu and configure ReactOS as a virtual machine.

### Requirements

- Ubuntu 22.04 or Ubuntu 24.04
- Internet connection
- Minimum 4 GB RAM recommended
- Sufficient free disk space
- ReactOS BootCD ISO file
(if you have the old version of the virtual box you can update by this part)

## Part 1: Remove Older VirtualBox Installations

**Step 1: Open Terminal**

Press `Ctrl + Alt + T`.

**Step 2: Stop running VirtualBox processes**

```
sudo killall -9 VBoxSVC VBoxXPCOMIPCD VirtualBox VirtualBoxVM 2>/dev/null
```

**Step 3: Remove old VirtualBox packages**

```
sudo apt purge -y virtualbox virtualbox-*
sudo apt autoremove -y
```

**Step 4: Fix interrupted package configurations**

```
sudo dpkg --configure -a
sudo apt --fix-broken install
```

## Part 2: Install Oracle VM VirtualBox 7.2

**Step 1: Download Oracle's GPG signing key**

```
wget -O- https://www.virtualbox.org/download/oracle_vbox_2016.asc | sudo gpg --dearmor --yes -o /usr/share/keyrings/oracle-virtualbox-2016.gpg
```

**Step 2: Add the official Oracle repository**

```
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/oracle-virtualbox-2016.gpg] https://download.virtualbox.org/virtualbox/debian $(lsb_release -cs) contrib" | sudo tee /etc/apt/sources.list.d/virtualbox.list
```

**Step 3: Update package lists**

```
sudo apt update
```

**Step 4: Install VirtualBox**

```
sudo apt install -y virtualbox-7.2
```

**Step 5: Add the user to the vboxusers group**

```
sudo usermod -aG vboxusers $USER
```

Restart or log out and log back in to apply the changes.

**Step 6: Verify installation**

```
dpkg -l | grep -i virtualbox
```

## Part 3: Download and Extract ReactOS

**Step 1: Create a ReactOS folder**

```
mkdir -p ~/Downloads/ReactOS
```

**Step 2: Navigate to the folder**

```
cd ~/Downloads/ReactOS
```

**Step 3: Download ReactOS**

Visit the official website:

[https://reactos.org/](https://reactos.org/)

Download the ReactOS 0.4.16 BootCD ZIP archive.

**Step 4: Install unzip**

```
sudo apt install -y unzip
```

**Step 5: Extract the ZIP file**

```
unzip ReactOS-0.4.16-i386.zip
```

**Step 6: Verify extracted files**

```
ls -lh
```

Locate the extracted ReactOS ISO file.

## Part 4: Create and Configure ReactOS Virtual Machine

**Step 1: Open VirtualBox**

```
virtualbox
```

**Step 2: Create a new virtual machine**

Click New and enter:

- Name: ReactOS
- ISO Image: Select ReactOS ISO
- Type: Microsoft Windows
- Version: Windows 2003 (32-bit) or Windows XP (32-bit)

**Step 3: Configure Motherboard settings**

- Base Memory: 1024 MB or 512MB
- Enable EFI: Unchecked

**Step 4: Configure Processor settings**

- Number of CPUs: 1
- Enable PAE/NX: Unchecked

**Step 5: Configure Display settings**

- Video Memory: 64 MB
- Graphics Controller: VBoxVGA, if available
- Enable 3D Acceleration: Unchecked

**Step 6: Configure USB settings**

- Select USB 1.1 (OHCI) Controller, if available.
- Alternatively, disable USB during installation.

## Part 5: Install ReactOS Inside VirtualBox

1. Select the ReactOS virtual machine.
2. Click Start.
3. Press Enter at the boot menu.
4. Select your preferred language and keyboard layout.
5. Select Install ReactOS.
6. Choose the available unpartitioned disk space.
7. Select FAT file system and Quick Format.
8. Accept the default installation directory: `\ReactOS`.
9. Wait until the installation files are copied.
10. Install the bootloader on the hard disk (MBR and VBR).
11. Open Devices → Optical Drives → Remove disk from virtual drive.
12. Press Enter to restart the virtual machine.
13. Complete the graphical setup wizard.

## Part 6: Troubleshooting

### 1. Guru Meditation Error on Boot

**Step 1: Check KVM modules**

```
lsmod | grep kvm
```

**Step 2: For Intel processors**

```
sudo modprobe -r kvm_intel
```

**Step 3: For AMD processors**

```
sudo modprobe -r kvm_amd
```

If the module is in use, close applications using it before unloading it.

### 2. Kernel Driver Not Installed (rc=-1908)

**Step 1: Configure VirtualBox kernel modules**

```
sudo /sbin/vboxconfig

```
sudo /sbin/vboxconfig

1995 sudo /sbin/vboxconfig; sudo modprobe vboxdrv; mokutil --sb-state

1996 sudo mokutil --import /var/lib/shim-signed/mok/MOK.der

1997 sudo reboot

**Step 2: Check Secure Boot**

If Secure Boot is enabled, complete the MOK key enrollment process when prompted during restart.

**Step 3: Restart VirtualBox**

Open VirtualBox again and start the ReactOS virtual machine.

## Conclusion

Oracle VM VirtualBox provides a virtual environment to install and run different operating systems on Ubuntu.

After completing this practical, students will be able to:

- Install Oracle VM VirtualBox 7.2.
- Download and extract ReactOS.
- Create and configure a virtual machine.
- Install ReactOS inside VirtualBox.
- Identify and troubleshoot common installation errors.

**Result:** Oracle VM VirtualBox 7.2 and ReactOS are installed and configured on Ubuntu.

made by
Goutham and loverboyuday
