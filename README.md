# pfSense firewall lab in Oracle VirtualBox

**Aftab Shekh · [@akskalol](https://github.com/akskalol) · Network security home lab**

I installed pfSense CE 2.9.2 in VirtualBox and configured three interfaces. My goal is to control which services a workstation can reach on a server. I put the workstation and server on separate virtual networks so their traffic will pass through pfSense.

**Progress** — The firewall boots from its virtual disk. I verified all three IPv4 assignments in the pfSense console. Client-to-server traffic and firewall policy tests are still pending.

## Network design

```mermaid
flowchart TD
    NAT["VirtualBox NAT"] ---|WAN · em0| FW["pfSense CE 2.9.2"]
    FW ---|LAN · em1| LAN["FW-LAN · 192.168.10.0/24"]
    FW ---|OPT1 · em2| DMZ["FW-DMZ · 192.168.20.0/24"]
    LAN -.- K["Planned Kali client · 192.168.10.10"]
    DMZ -.- U["Planned Ubuntu server · 192.168.20.10"]
```

Solid lines show the firewall connections I configured. Dotted lines show the two VMs I plan to add.

| pfSense interface | VirtualBox connection | IPv4 address observed after boot | Purpose |
|---|---|---|---|
| WAN · `em0` | Adapter 1 · NAT | `10.0.2.15/24` via DHCP | Internet access for installation |
| LAN · `em1` | Adapter 2 · Internal Network · `FW-LAN` | `192.168.10.1/24` static | Gateway for the workstation |
| OPT1 · `em2` | Adapter 3 · Internal Network · `FW-DMZ` | `192.168.20.1/24` static | Gateway for the server network |

The WAN address can change when the DHCP lease renews. OPT1 is the console name for the interface I use as the DMZ.

## What I built

1. I created a VM on Windows with 2 virtual CPUs, 2 GB RAM and a 20 GB virtual disk.
2. I set up two VirtualBox internal networks and used NAT only for the WAN adapter. I matched the adapter MAC addresses to the interfaces shown by the installer.
3. I assigned the LAN address manually and disabled its DHCP server so I can give the test client a fixed address.
4. I installed pfSense CE on a single ZFS disk with GPT, then booted from the virtual hard disk.
5. I assigned the third interface as OPT1 and set its IPv4 address to `192.168.20.1/24`. I left its upstream gateway blank because this is a directly connected network.

## Installation evidence

| LAN configuration | Virtual disk | Installation complete |
|---|---|---|
| [![LAN at 192.168.10.1/24 with DHCP disabled](evidence/01-lan-settings.png)](evidence/01-lan-settings.png) | [![20 GB VirtualBox disk selected for ZFS](evidence/02-zfs-disk.png)](evidence/02-zfs-disk.png) | [![Netgate installer reports post-installation setup done](evidence/03-installation-complete.png)](evidence/03-installation-complete.png) |

## What I learned while troubleshooting

**The interface names changed.** The installer initially showed two adapters. When all three appeared, the LAN moved from `em0` to `em1`. Matching MAC addresses let me identify the NAT adapter correctly before assigning WAN. Choosing the first interface without checking could have put the wrong network on WAN.

**The installer came back after reboot.** I checked the boot media and started the VM from its virtual disk. Seeing the pfSense console with the expected interface addresses confirmed that I was running the installed system.

## Next tests

| Planned test | Evidence I will collect |
|---|---|
| Configure Kali on FW-LAN and Ubuntu Server on FW-DMZ | Each VM’s address, default route and gateway connectivity |
| Establish a baseline with nginx and OpenSSH running | Listening ports on Ubuntu and successful TCP connections from Kali before adding the block |
| Allow HTTP and block SSH from Kali to Ubuntu | HTTP response and matching pfSense pass and block logs for TCP ports 80 and 22 |
| Compare packet captures with firewall logs | Connection timing and TCP flags matched to the rule action |

An SSH timeout alone would leave the cause unclear. I will check that the service worked before the rule change and confirm that pfSense logged the blocked connection.
