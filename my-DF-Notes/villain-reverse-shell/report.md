# Villain Framework Reverse Shell Report

## ⚙️ Setup Info

- Payload: `windows/reverse_tcp/powershell`
- LHOST: 192.168.56.101
- LPORT: 4444

## 🔁 Payload Delivery Method

The payload was generated in Villain with the specified LHOST and LPORT, copied to the clipboard, and executed on the target Windows VM. This established a reverse TCP PowerShell session back to the attacker machine.

## 🖥️ Captured Info

- Hostname: NANDITHA
- IP Address: 192.168.56.1 (Host-only) / 192.168.0.129 (Wi-Fi)
- User: nanditha\hp

## 🔎 Enumeration Performed

PS C:\WINDOWS\system32> whoami
nanditha\hp

PS C:\WINDOWS\system32> ipconfig

Windows IP Configuration

Ethernet adapter Ethernet 2:

Media State . . . . . . . . . . . : Media disconnected
Connection-specific DNS Suffix . :

Unknown adapter Local Area Connection:

Media State . . . . . . . . . . . : Media disconnected
Connection-specific DNS Suffix . :

Ethernet adapter Ethernet 4:

Connection-specific DNS Suffix . :
Link-local IPv6 Address . . . . . : fe80::e786:551f:aae0:3bc1%20
IPv4 Address. . . . . . . . . . . : 192.168.56.1
Subnet Mask . . . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . . . :

Ethernet adapter Ethernet 5:

Connection-specific DNS Suffix . :
Link-local IPv6 Address . . . . . : fe80::43f8:acb9:8483:7d47%76
Autoconfiguration IPv4 Address. . : 169.254.173.66
Subnet Mask . . . . . . . . . . . : 255.255.0.0
Default Gateway . . . . . . . . . :

Wireless LAN adapter Local Area Connection\* 1:

Media State . . . . . . . . . . . : Media disconnected
Connection-specific DNS Suffix . :

Wireless LAN adapter Local Area Connection\* 2:

Media State . . . . . . . . . . . : Media disconnected
Connection-specific DNS Suffix . :

Wireless LAN adapter Wi-Fi:

Connection-specific DNS Suffix . : lan
Link-local IPv6 Address . . . . . : fe80::566a:e7c7:4881:1bf3%19
IPv4 Address. . . . . . . . . . . : 192.168.0.129
Subnet Mask . . . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . . . : 192.168.0.1

Ethernet adapter Bluetooth Network Connection:

Media State . . . . . . . . . . . : Media disconnected
Connection-specific DNS Suffix . :

Ethernet adapter Ethernet:

Media State . . . . . . . . . . . : Media disconnected
Connection-specific DNS Suffix . :

PS C:\WINDOWS\system32> systeminfo

Host Name: NANDITHA
OS Name: Microsoft Windows 11 Home Single Language
OS Version: 10.0.26100 N/A Build 26100
OS Manufacturer: Microsoft Corporation
OS Configuration: Standalone Workstation
OS Build Type: Multiprocessor Free
Registered Owner: indum123@gmail.com
Registered Organization: HP
Product ID: 00342-42640-48785-AAOEM
Original Install Date: 29-06-2025, 17:09:52
System Boot Time: 28-07-2025, 12:21:31
System Manufacturer: HP
System Model: Victus by HP Gaming Laptop 15-fa0xxx
System Type: x64-based PC
Processor(s): 1 Processor(s) Installed.
[01]: Intel64 Family 6 Model 154 Stepping 3 GenuineIntel ~2300 Mhz
BIOS Version: AMI F.28, 19-08-2024
Windows Directory: C:\WINDOWS
System Directory: C:\WINDOWS\system32
Boot Device: \Device\HarddiskVolume1
System Locale: en-us;English (United States)
Input Locale: 00004009
Time Zone: (UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi
Total Physical Memory: 16,052 MB
Available Physical Memory: 3,561 MB
Virtual Memory: Max Size: 22,220 MB
Virtual Memory: Available: 1,585 MB
Virtual Memory: In Use: 20,635 MB
Page File Location(s): C:\pagefile.sys
Domain: WORKGROUP
Logon Server: \\NANDITHA
Hotfix(s): 4 Hotfix(s) Installed.
[01]: KB5056579
[02]: KB5063878
[03]: KB5064485
[04]: KB5065381
Network Card(s): 7 NIC(s) Installed.
[01]: ExpressVPN TAP Adapter
Connection Name: Ethernet 2
Status: Media disconnected
[02]: ExpressVPN TUN Driver
Connection Name: Local Area Connection
Status: Media disconnected
[03]: Intel(R) Wi-Fi 6E AX211 160MHz
Connection Name: Wi-Fi
DHCP Enabled: Yes
DHCP Server: 192.168.0.1
IP address(es)
[01]: 192.168.0.129
[02]: fe80::566a:e7c7:4881:1bf3
[04]: Realtek Gaming GbE Family Controller
Connection Name: Ethernet
Status: Media disconnected
[05]: Bluetooth Device (Personal Area Network)
Connection Name: Bluetooth Network Connection
Status: Media disconnected
[06]: VirtualBox Host-Only Ethernet Adapter
Connection Name: Ethernet 4
DHCP Enabled: No
IP address(es)
[01]: 192.168.56.1
[02]: fe80::e786:551f:aae0:3bc1
[07]: VirtualBox Host-Only Ethernet Adapter
Connection Name: Ethernet 5
DHCP Enabled: No
IP address(es)
[01]: 169.254.173.66
[02]: fe80::43f8:acb9:8483:7d47
Virtualization-based security: Status: Running
Required Security Properties:
Available Security Properties:
Base Virtualization Support
Secure Boot
DMA Protection
Secure Memory Overwrite
UEFI Code Readonly
SMM Security Mitigations 1.0
Mode Based Execution Control
APIC Virtualization
Services Configured:
Hypervisor enforced Code Integrity
Services Running:
Hypervisor enforced Code Integrity
App Control for Business policy: Enforced
App Control for Business user mode policy: Off
Security Features Enabled:
Hyper-V Requirements: A hypervisor has been detected. Features required for Hyper-V will not be displayed.

ipconfig

# Showed multiple interfaces, key IPv4 addresses:

# 192.168.56.1 (VirtualBox Host-only)

# 192.168.0.129 (Wi-Fi)

systeminfo

# OS: Microsoft Windows 11 Home Single Language

# OS Version: 10.0.26100 N/A Build 26100

# System Manufacturer: HP

# System Model: Victus by HP Gaming Laptop 15-fa0xxx

# Total Physical Memory: 16,052 MB

## 🛑 Final Verification

# echo "https://github.com/<nkrisk17>"

## 🖼️ Screenshots

![Villain Output](screenshots/villain_output1.png)  
![Villain Output](screenshots/villain_output2.png)  
![Villain Output](screenshots/villain_output3.png)  
![Villain Output](screenshots/villain_output4.png)  
![Villain Output](screenshots/villain_output5.png)  
![Villain Output](screenshots/villain_output6.png)  
![Villain Output](screenshots/villain_output7.png)
![Villain Output](screenshots/villain_output8.png)
