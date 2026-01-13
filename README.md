# Learning Gentoo

This repository contains my Gentoo Linux learning experience through a VM.  

## Purpose

Learning operating system concepts by building Gentoo from scratch:  
- Manual kernel configuration  
- Understanding the boot process  
- System initialization and services  
- Package management with Portage  

## Prerequisites  

### (For Fedora) Host requirements

```
# Install virtualization packages
sudo dnf install @virtualization

# Enable and start libvirtd
sudo systemctl enable --now libvirtd

# Add user to libvirt group
sudo usermod -aG libvirt $(whoami)
# Log out and back in for group changes to take effect

# Install additional tools
sudo dnf install virt-viewer wget
```  

## Quick Start

### 1. Download Gentoo ISO

I downloaded the amd64 minimal installation CD by the date: 2026-01-11 with the
following command:  

```bash
wget https://distfiles.gentoo.org/releases/amd64/autobuilds/20260111T160052Z/install-amd64-minimal-20260111T160052Z.iso
```  

I recommend you install the latest.  

### 2. Install Gentoo on the VM  

```bash
sudo virt-install \
--name gentoo \
--memory 4096 \
--vcpus 1 \
--disk size=30 \
--cdrom /home/<USER-NAME>/VMs/isos/install-amd64-minimal-20260111T160052Z \
--os-variant generic \
--network default \
```  

$sudo$ must be used as virt-install by default without $sudo$ works on qemu:///system
while qemu:///user is the one needed, because virt-manager reads qemu:///user
immediately instead of qemu:///system.  
RAM made 4096 for compiling purposes.  
Due to certain bugs CPU cores are set in installation config as 1 but are
edited in gentoo.xml to 4.  
