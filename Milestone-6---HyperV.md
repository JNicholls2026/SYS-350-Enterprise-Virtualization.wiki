## Reflection

HyperV is not great, it is very clunky but this lab went smoothly. The only issues I had were differences in Win10 and Win11. My muscle memory was challenged. Even though ESXi is much better, HyperV was still alot of fun to learn. I do find it interesting how the actual Hypervisor has a GUI instead of a WebUI.

## Installing HyperV and Windows Admin Center - WAC

### Installing HyperV

1. Make a bootable ISO of Windows Server 2019 using Rufus

2. Install Server 2019 directly on your server and select DataCenter (Desktop Experience)

3. Once Windows Server is installed, under "Roles and Features" find and select HyperV

4. Install HyperV

### Installing WAC

1. On your Server 2019 box, traverse to: https://aka.ms/WACDownload

2. Run the .exe

3. Open the "Windows Admin Center" Program OR travel to: https://localhost:6516/

## Importing fw01-james + wks01-james ISOs

I used a USB for this process. I put the ISOs on it and plugged it into my server since there was no other easy way to upload them.

## Firewall + Networks Configuration

### Configuring HyperV Networks

1. After HyperV is installed, Open Virtual Switch Manager

2. Create 2 Networks:

   WAN-JNicholls

      * External Network (Check which outward interface is in use)

   LAN-JNicholls

      * Internal Network

### Configuring Firewall - Basic config as of now

1. Open Hyper-V Manager

2. New > Virtual Machine

   * Gen 2

   * I put it on the LAN network to start

3. Storage

   * I made it a 12GB Hard Drive since pfSense is small

   * Point to the ISO with the Disk

4. Finish Creation

5. Right Click VM > Settings

6. Add Hardware > Network Adapter

7. Security > Disable Secure Boot

8. Memory > 2GB of RAM

9. 2vCPUs

10. Power on and connect to pfSense

11. Assign Interfaces (Not straightforward, pay attention)

12. Assign IP Addresses

## Configuring Windows 11

1. Import and Create VM like the Firewall with some changes

   * 4GB of RAM

   * 1 Network Card - LAN

   * I made the storage 65GB due to Windows needing alot

   * Security > Enable TPM

2. Power On and Connect

3. Basic Install

4. Bypass Network Config

   Shift F10
```
oobe\bypassnro
```

5. Setup a temp static IP

6. Browse to Firewall IP

7. Setup DHCP

8. Enable DHCP