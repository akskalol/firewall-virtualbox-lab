# MINI SOC LAB

Complete Lab Setup and Configuration Guide

Project: Mini Security Operations Center (SOC) Lab
Platform: VMware Workstation
SIEM: Splunk Enterprise
Operating Systems: Kali Linux, Debian 13 XFCE, Windows 11
Network Configuration: VMware NAT

## 1. Introduction

A Security Operations Center (SOC) is a centralized environment where security-related information from computers, servers, and networks can be collected and monitored.

This project focuses on building a small SOC lab using virtualization. The lab uses three virtual machines to demonstrate the basic setup of a centralized log collection environment.

Splunk Enterprise is installed on Debian 13 XFCE. Windows 11 sends its Windows Event Logs to Splunk using the Splunk Universal Forwarder. Debian collects its own authentication logs locally.

Kali Linux is included as the third virtual machine in the lab environment.

This guide covers only the installation and configuration of the lab infrastructure and log collection.

## 2. Understanding Splunk and Splunk Architecture

### 2.1 What is Splunk?

Splunk is a software platform used to collect, store, search, and analyze machine-generated data.
Machine-generated data includes:

Windows Event Logs.

Linux authentication logs.

Application logs.

Server logs.

Network device logs.

In this project, Splunk Enterprise acts as the central platform for receiving and searching logs from the lab machines.

### 2.2 What is SIEM?

SIEM stands for Security Information and Event Management.
A SIEM platform collects information from different systems and provides a centralized location to search and analyze that information.
Splunk Enterprise can be used as a SIEM platform because it can collect and index logs from multiple machines.

### 2.3 Important Splunk Components

## 1. Forwarder

A forwarder collects data from a machine and sends it to a Splunk receiving server.
This project uses Splunk Universal Forwarder on Windows 11.

## 2. Indexer

The Indexer receives incoming data, processes it, and stores it in indexes so that the data can be searched later.
In this project, the Debian Splunk Enterprise installation performs the Indexer role.

## 3. Search Head

The Search Head provides the interface used to search and analyze indexed data.
In this project, the same Debian Splunk Enterprise installation also performs the Search Head role.

## 4. Deployment Server

A Deployment Server centrally manages configurations for multiple Splunk forwarders.
It is a general Splunk architecture component, but a separate Deployment Server is not deployed in this project.

## 5. Heavy Forwarder

A Heavy Forwarder is a full Splunk Enterprise instance that can receive, process, and forward data.
It is not deployed in this project.

## 6. License Manager

The License Manager manages Splunk licensing information.

## 7. Monitoring Console

The Monitoring Console provides information about the health and performance of Splunk components.
These management features are not separate virtual machines in this lab.

### 2.4 General Splunk Architecture

Explanation: Data is collected from different machines and delivered to the Indexer. The Search Head provides the interface for searching indexed information. Optional components can be added in larger Splunk deployments.

### 2.5 How Splunk Processes Data

The Indexer and Search Head are logical roles. In this small lab, both roles run on one Splunk Enterprise installation on Debian 13.

## 3. Project Objectives

Install VMware Workstation.

Create three virtual machines.

Install Kali Linux.

Install Debian 13 XFCE.

Install Windows 11.

Install Splunk Enterprise on Debian.

Configure Splunk receiving on port 9997.

Configure Debian authentication log collection.

Install Splunk Universal Forwarder on Windows 11.

Configure Windows Event Log collection.

Verify the log collection configuration.

## 4. Mini SOC Lab Architecture

The lab consists of exactly three virtual machines.

| Virtual Machine | Operating System | Purpose |
| --- | --- | --- |
| VM 1 | Kali Linux | Linux lab machine |
| VM 2 | Debian 13 XFCE | Splunk Enterprise server and Linux log source |
| VM 3 | Windows 11 | Windows machine with Splunk Universal Forwarder |

### 4.1 Overall Architecture

Explanation:

Kali Linux is connected to the VMware NAT network.

Debian 13 XFCE hosts Splunk Enterprise.

Windows 11 runs Splunk Universal Forwarder.

Windows forwards its configured event logs to Debian.

Debian monitors its own authentication log locally.

Splunk Web is accessed through port 8000.

All three VMs must be connected to the same VMware NAT network for this lab design.

## 5. Software Requirements

| Software | Purpose | Official Download |
| --- | --- | --- |
| VMware Workstation | Virtualization platform | VMware Workstation |
| Kali Linux | Linux virtual machine | Kali Linux |
| Debian 13 | Splunk server operating system | Debian |
| Windows 11 | Windows virtual machine | Windows 11 |
| Splunk Enterprise | Central log collection and search | Splunk Enterprise |
| Splunk Universal Forwarder | Windows log forwarding | Universal Forwarder |

Official Splunk documentation:

Splunk Enterprise: Splunk Enterprise Docs

Universal Forwarder: Universal Forwarder Docs

inputs.conf: inputs.conf Reference

outputs.conf: outputs.conf Reference

## 6. Hardware Requirements

Suggested host computer requirements:

| Component | Recommended |
| --- | --- |
| Processor | 4 cores or higher |
| RAM | 16 GB or higher |
| Storage | 100 GB free space recommended |
| Virtualization | Intel VT-x or AMD-V enabled |
| Network | Internet connection |

Suggested VM allocation:

| VM | RAM | CPU | Disk |
| --- | --- | --- | --- |
| Kali Linux | 2 GB | 2 cores | 25 GB |
| Debian 13 XFCE | 4 GB | 2 cores | 50 GB |
| Windows 11 | 4–6 GB | 2 cores | 64 GB or more |

These are suggested allocations. Adjust them based on the host computer's available resources.

## 7. VMware Workstation Installation

### 7.1 Download VMware Workstation

Open the official VMware Workstation download website.

Download the installer for your operating system.

Run the installer.

Follow the installation wizard.

Accept the license agreement.

Complete the installation.

Restart the computer if requested.

### 7.2 Open VMware Workstation

Open VMware Workstation.

Select Create a New Virtual Machine.

Choose the typical installation option for a simple setup.

Select the operating system installation ISO.

Provide the VM name.

Configure RAM, processor, and disk size.

Finish creating the virtual machine.

Repeat these steps for all three virtual machines.

## 8. VMware NAT Network Configuration

### 8.1 What is NAT?

NAT stands for Network Address Translation.
VMware NAT allows virtual machines to access external networks through the host computer's network connection.
For this project, all three virtual machines must use the same NAT network, typically named VMnet8.
Do not configure a Host-only network for this lab.

### 8.2 Configure NAT

For each virtual machine:

Open VMware Workstation.

Select the virtual machine.

Open VM Settings.

Select Network Adapter.

Select NAT: Used to share the host's IP address.

Click OK.

Repeat for Kali Linux, Debian 13 XFCE, and Windows 11.

### 8.3 Find the Debian NAT IP Address

On Debian, open Terminal and run:

~~~
ip addr
~~~

Or:

~~~
hostname -I
~~~

Identify the IPv4 address assigned to the Debian NAT network interface.
Use this address as: DEBIAN_NAT_IP
The address can change depending on VMware DHCP configuration. Always verify the current address before configuring Windows forwarding.

## 9. Kali Linux Installation

### 9.1 Download Kali Linux

Visit Kali Linux

Download the appropriate installer ISO.

Open VMware Workstation.

Create a new virtual machine.

Select the Kali Linux ISO.

Assign the recommended RAM and CPU.

Create the virtual disk.

Start the virtual machine.

### 9.2 Install Kali Linux

Select the graphical installation option.

Choose the language.

Select the location and keyboard layout.

Configure the hostname.

Create the user account.

Configure the disk partitioning.

Install the required system packages.

Install the bootloader when prompted.

Finish the installation and reboot.

### 9.3 Verify Kali Linux

~~~
cat /etc/os-release
~~~

~~~
ip addr
~~~

Confirm that the machine is connected to the VMware NAT network.

## 10. Debian 13 XFCE Installation

Debian 13 XFCE is the central machine in this lab. Splunk Enterprise will be installed here.

### 10.1 Download Debian 13

Visit Debian

Download the Debian 13 installation ISO.

Create a new virtual machine in VMware.

Select the Debian ISO.

Assign RAM, CPU, and disk space.

Select NAT as the network adapter.

### 10.2 Install Debian 13

Start the virtual machine.

Select Graphical Install.

Choose the language.

Configure the location and keyboard.

Set the hostname.

Create the user account.

Configure the disk.

Select the XFCE desktop environment during software selection.

Complete the installation.

Reboot the virtual machine.

### 10.3 Verify Debian Version

~~~
cat /etc/os-release
~~~

Expected operating system information should identify Debian GNU/Linux 13 (trixie).
Check the kernel architecture and available disk space:

~~~
uname -m
~~~

~~~
df -h
~~~

### 10.4 Configure sudo Access

If the Debian user is not in the sudoers file, log in as root and run:

~~~
usermod -aG sudo debian
~~~

If the usermod command is not found, use:

~~~
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:$PATH
~~~

Then run the group command again. Log out and log in again to apply the group membership.
Verify:

~~~
groups
~~~

The output should include sudo.

## 11. Windows 11 Installation

### 11.1 Download Windows 11

Visit Windows 11

Download the Windows 11 ISO.

Open VMware Workstation.

Create a new virtual machine.

Select the Windows 11 ISO.

Assign memory, CPU, and disk space.

Select NAT for the network adapter.

### 11.2 Install Windows 11

Start the virtual machine.

Follow the Windows installation wizard.

Select the language and keyboard layout.

Choose the Windows edition.

Accept the license terms.

Select the installation disk.

Complete the installation.

Configure the Windows user account.

Finish the initial Windows setup.

### 11.3 Verify Windows Version

Open PowerShell and run:

winver

ipconfig

## 12. Splunk Enterprise Installation on Debian 13

Splunk Enterprise is installed on Debian 13 XFCE and performs two logical roles: Indexer and Search Head.

### 12.1 Download Splunk Enterprise

Visit Splunk Enterprise and download the Debian Linux .deb package.
The package used during this lab setup was: splunk-10.9.0.3-ea9017c935fa-linux-amd64.deb (the version and package name may differ if downloading a newer release).

### 12.2 Install Splunk

~~~
sudo dpkg -i splunk-10.9.0.3-ea9017c935fa-linux-amd64.deb
~~~

~~~
dpkg -s splunk
~~~

The package should show: Status: install ok installed

### 12.3 Verify Splunk Service Account

~~~
id splunk
~~~

~~~
ls -ld /opt/splunk
~~~

### 12.4 Start Splunk Enterprise

~~~
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
~~~

Review and accept the license agreement.

Create the Splunk administrator username and password.

Wait for Splunk to finish starting.

### 12.5 Open Splunk Web

Open a browser on Debian and visit http://localhost:8000 and log in using the Splunk administrator account.

## 13. Configure Splunk Receiving Port 9997

### 13.1 Enable Receiving

Open Splunk Web and log in.

Open Settings -> Forwarding and Receiving -> Configure Receiving -> New Receiving Port.

Enter 9997 and save the configuration.

### 13.2 Verify the Receiving Port

~~~
sudo ss -lntp | grep 9997
~~~

### 13.3 Important Splunk Ports

| Port | Purpose |
| --- | --- |
| 8000 | Splunk Web interface |
| 8089 | Splunk management interface |
| 9997 | Receiving forwarded Splunk data |

Important: Port 9997 is used for Splunk-to-Splunk data receiving. It is not the HTTPS management endpoint. Do not configure a Deployment Client or HTTPS broker connection to use port 9997 as though it were port 8089.

## 14. Debian Authentication Log Collection

In this project, Splunk Enterprise monitors the local Debian authentication log directly. A separate Universal Forwarder is not required on Debian.

### 14.1 Check Whether auth.log Exists

~~~
ls -l /var/log/auth.log
~~~

### 14.2 Install rsyslog

~~~
sudo apt update
~~~

~~~
sudo apt install rsyslog -y
~~~

~~~
sudo systemctl enable --now rsyslog
~~~

~~~
systemctl status rsyslog
~~~

~~~
ls -l /var/log/auth.log
~~~

### 14.3 Give Splunk Permission to Read Authentication Logs

~~~
sudo usermod -aG adm splunk
~~~

~~~
groups splunk
~~~

~~~
sudo -u splunk /opt/splunk/bin/splunk restart
~~~

Expected groups splunk output: splunk : splunk adm

### 14.4 Add auth.log to Splunk

Open Splunk Web -> Settings -> Add Data -> Files & Directories.

Enter the path: /var/log/auth.log

Continue to input settings.

Select source type: linux_secure (if available; otherwise syslog).

Select the Search & Reporting app context.

Set host value to debian.

Select the main index.

Review and submit.

### 14.5 Verify Debian Authentication Logs

~~~
index=main source="/var/log/auth.log"
~~~

## 15. Windows 11 Universal Forwarder Installation

### 15.1 Download Universal Forwarder

Visit Universal Forwarder and download the Windows installer.

### 15.2 Install Universal Forwarder

Open the downloaded installer and accept the license agreement.

Select installation options and configure the required administrator account when prompted.

Configure the receiving Splunk server destination: DEBIAN_NAT_IP:9997

Complete the installation.

Note: The Splunk administrator account on Debian and the Universal Forwarder installation credentials on Windows are separate credentials.

### 15.3 Verify the Windows Forwarder Service

Open PowerShell as Administrator:

~~~
Get-Service SplunkForwarder
~~~

~~~
Restart-Service SplunkForwarder
~~~

## 16. Windows Event Log Configuration

This project configures the Security, System, and Application channels.

### 16.1 Locate inputs.conf

C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf

### 16.2 Configure Windows Event Logs

~~~
[WinEventLog://Security]
~~~

disabled = 0

index = main

~~~
[WinEventLog://System]
~~~

disabled = 0

index = main

~~~
[WinEventLog://Application]
~~~

disabled = 0

index = main

### 16.3 Restart the Forwarder

~~~
Restart-Service SplunkForwarder
~~~

~~~
Get-Service SplunkForwarder
~~~

## 17. Verify Windows Forwarder Configuration

### 17.1 Verify Forwarder Destination

~~~
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" list forward-server
~~~

### 17.2 Verify inputs.conf

~~~
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" btool inputs list --debug
~~~

### 17.3 Verify outputs.conf

~~~
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" btool outputs list --debug
~~~

### 17.4 Verify Network Connectivity

On Debian:

~~~
sudo ss -lntp | grep 9997
~~~

On Windows:

~~~
Test-NetConnection DEBIAN_NAT_IP -Port 9997
~~~

Expected: TcpTestSucceeded : True
If the test fails, check whether both VMs use the same VMware NAT network, whether the Debian IP address is correct, whether Splunk is running, whether port 9997 is listening, and whether the firewall allows TCP port 9997.

### 17.5 Check the Forwarder Log

C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log

### 17.6 Verify Events in Splunk

Open Splunk Web (http://localhost:8000) and run:

~~~
index=main earliest=-24h
~~~

## Completion checks

See [current progress](README.md) and [verification searches](verification.spl). Replace DEBIAN_NAT_IP with the current guest address.
