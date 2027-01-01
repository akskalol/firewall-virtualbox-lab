# Mini SOC lab

This VMware Workstation lab brings Debian authentication logs and Windows event logs together in Splunk Enterprise. All three guests use the same VMware NAT network.

## Build progress

| Guest | vCPUs | RAM | Disk | Installation status |
| --- | ---: | ---: | ---: | --- |
| Kali Linux 2026.4 | 2 | 2 GB | 25 GB | Booted and received a DHCP lease |
| Debian 13 with Xfce | 2 | 4 GB | 50 GB | Splunk Enterprise 10.9.0.3 running. Splunk Web login verified |
| Windows 11 Pro | 2 | 6 GB | 80 GB | Setup complete with virtual TPM. WIN11-SOC received a DHCP lease |

## Windows 11 installation notes

Windows Setup initially stopped at the TPM 2.0 check. With the VM powered off, I enabled partial encryption in VMware Workstation and added a virtual Trusted Platform Module. I booted the installer from the virtual SATA CD/DVD drive and completed Windows 11 Pro setup.

All three guests received DHCP leases on the same VMware NAT subnet.

## Splunk receiver verification

I started Splunk Enterprise under the dedicated `splunk` account on Debian and signed in to Splunk Web on port 8000. I then tested the receiving port from PowerShell on `WIN11-SOC`.

```powershell
Test-NetConnection 192.168.78.129 -Port 9997
```

The test returned `TcpTestSucceeded : True`. This confirms that Windows could reach the receiver. The Debian address came from DHCP, so check it with `hostname -I` before repeating the test.

The next step is to install the Windows Universal Forwarder and verify that Security, System and Application events appear in Splunk. Debian authentication log collection also remains unverified.

## Planned log flow

~~~mermaid
flowchart LR
  W["Windows Security, System and Application"] --> F["Universal Forwarder"]
  F -->|TCP 9997| S["Splunk Enterprise on Debian"]
  A["Debian /var/log/auth.log"] --> S
  S --> UI["Splunk Web on port 8000"]
~~~

Kali is a separate lab guest. It has no forwarding role in this design.

## Reproduce the lab

1. Follow the [student setup guide](GUIDE.md). Use Debian 13 as the guest type where available. The original Linux VMs used VMware's Debian 12 compatibility profile.
2. For Windows 11, enable UEFI and Secure Boot, encrypt the VM files required for a virtual TPM, then add the Trusted Platform Module. Store the encryption password separately.
3. Finish Windows setup. Install Splunk Enterprise on Debian and enable receiving on TCP 9997. Confirm the current Debian address with `hostname -I`.
4. Install the Universal Forwarder inside the Windows guest. Merge [inputs.conf](inputs.conf) into the forwarder's local configuration and set the receiving destination in the installer.
5. Run the [verification searches](verification.spl) individually in Splunk Web. Confirm the Debian source and all three Windows channels before marking collection complete.

The [Kali launcher](Start-Kali.cmd) expects a local Kali/Kali.vmx beside the launcher. VM files and vendor installers are excluded.

## VMware templates

The three .vmx.example files document selected hardware settings. Create each VM and its virtual disk in Workstation using the table above. Select your own installer ISO in place of installer.iso. For Windows, configure encryption and the virtual TPM in Workstation. These templates omit machine identifiers and encrypted state.
