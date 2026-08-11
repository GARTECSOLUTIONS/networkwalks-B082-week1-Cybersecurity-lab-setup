# networkwalks-B082-week1-Cybersecurity-lab-setup
Cybersecurity Lab setup
<img width="956" height="400" alt="image" src="https://github.com/user-attachments/assets/2de3fe26-8041-4987-a42c-678cef001d9d" />
network settings
<img width="956" height="400" alt="image" src="https://github.com/user-attachments/assets/b2464247-31ca-4352-910a-c326a4166eff" />
Kali linux
<img width="956" height="463" alt="image" src="https://github.com/user-attachments/assets/8f9755dd-bdcb-4b7f-8747-cf3afe7bac44" />
Kali Network settings<img width="956" height="464" alt="image" src="https://github.com/user-attachments/assets/e484e76c-8560-4292-9349-bf56fa1b316c" />

<img width="575" height="117" alt="image" src="https://github.com/user-attachments/assets/80dbc63e-ad31-46a2-afca-fe4729c6fb6a" />    
---
📍PROJECT OVERVIEW
---
This project focuses on setting up a virtual cybersecurity and penetration-testing laboratory using VirtualBox and Kali Linux.

The purpose of the lab is to create a controlled environment where cybersecurity tools, network scanning, reconnaissance, vulnerability assessment, and other security-testing activities can be performed safely and repeatedly.

The lab is configured on a private virtual network so that additional machines can be added later and used as targets for authorized security testing.

---
🎯 Objectives
---
Build a dedicated cybersecurity lab by: Installing and configuring Virtual Box Deploying Kali Linux as a virtual machine  Creating a private NAT network Configuring network and assigning a static IP to Kali Verifying network and DNS functionality Saving a clean snapshot for recovery Documenting the setup Preparing the environment for future security projects

---
🛡️ Purpose
---
To provide an isolated, controlled space for cybersecurity training and authorized testing, including:
Recon, scanning, vulnerability testing, packet capture, web security, exploitation, and tool practice.

⚠️ IMPORTANT:
Use this lab only on systems you own or are authorized to test. Unauthorized testing is prohibited.

---
🏷️LAB ARCHITECTURE
---
<img width="955" height="509" alt="image" src="https://github.com/user-attachments/assets/f9dd8513-7766-4d39-8e0b-47fec9e21d38" />

Additional target machines can be added to the same virtual network in future projects.

---
⚙️ Lab Configuration
---
|🧩 Component	|⚙️ Configuration |
|:--- |:--- |
|🖥️ Host OS	| Windows 10 |
|🧠 Host RAM |	8 GB |
|⚡ Processor |	Intel Core i7 |
|🧰 Hypervisor |	VirtualBox 7.2 |
|🐉 Security OS	| Kali Linux 2026.2 |
|🧠 Kali RAM	| 2048 MB |
|🌐 Virtual Network	| NAT Network|
|📡 Network Address	| 10.0.0.0/24|
|🐧 Kali IP Address	|10.0.0.2/24|
|🚪 Default Gateway	|10.0.0.1|
|🌍 DNS Server|	8.8.8.8|
|🔮 Future VM Range	|10.0.0.3–10.0.0.99|

---

LAB SETUP PROCEDUR
---
**Step 1.** Download & install 7-zip to extract kali Linux virtual machine package which may be distributed as a.7z archive

Tool: 7-Zip

---
**Step 2.** Download & install Virtualbox on your laptop/PC

VirtualBox was installed as the hypervisor
---

**Step 3.** Create NATNetwork 

A dedicated NAT Network was created in VirtualBox.

Configuration: Network Name: NatNetwork IPv4 Prefix: 10.0.0.0/24 DHCP: Enabled IPv6: Disabled

---
<img width="1911" height="1006" alt="image" src="https://github.com/user-attachments/assets/a0d06347-6e63-475e-a52f-962c51b14699" />
A NAT Network was selected because multiple virtual machines connected to the same NAT Network can communicate with one another while also having outbound network connectivity.

This will allow future attacker and target VMs to communicate within the lab.

---
**Step 4.** Download & import Kali Linux Virtual Machine in your Virtual box 

---
The Kali Linux virtual machine was downloaded from the official Kali Linux website (https ://kali.org/get-kali) and imported into VirtualBox.

The VM network adapter was configured as follows:
```
Adapter 1
Attached to: NAT Network
Network:     NatNetwork
Adapter Type: Intel PRO/1000 MT Desktop
```

The Virtual machine was allocated
```
RAM: 2819
```
<img width="1282" height="925" alt="image" src="https://github.com/user-attachments/assets/72a2c6df-f0cf-4807-a3cd-7ee67eed52b1" />

---
Step 5. Setup the IP configuration of Kali Linux 
---
The Kali Linux network configuration was checked and configured with a consistent IPv4 address.

Example configuration:
```
IP Address: 10.0.0.2
Subnet Mask: 255.255.255.0
Gateway: 10.0.0.1
DNS: 8.8.8.8
```
A consistent IP address makes it easier to document the lab and reference the Kali machine in future exercises.
<img width="1288" height="928" alt="image" src="https://github.com/user-attachments/assets/8bdc0705-df35-471b-822c-dc1a0783d45b" />

---
Step 6. Create a Clean VM Snapshot

After completing the initial configuration, a VirtualBox snapshot was created.

Example snapshot name: 
```My Backup of Fresh kali```

The snapshot represents the clean baseline of the laboratory.

If a future exercise changes or damages the VM configuration, the machine can be restored to this baseline.

---
🔎 Lab Verification
|✅ Test	|🧾 Command	|🎯 Expected Result|
|:--- |:--- |:---|
|🌐 Check IP address|	ip a |	Correct Kali IP displayed |
|📡 Test gateway |	ping 10.0.0.1	| Successful replies |
|🌍 Test Internet connectivity |	ping 8.8.8.8 |	Successful replies |
|🔎 Test DNS resolution |	nslookup networkwalks.com |	Domain resolves
|🧰 Verify Nmap	| nmap --version |	Nmap version displayed |
|🔄 Verify snapshot	| Restore snapshot and run ip a | Baseline configuration restored |

Example Results
```bash
IP Address: 
10.0.0.2/24

Gateway:
10.0.0.1

DNS:
8.8.8.8
---
```
🐞 Problems Encountered & Solutions
---
Documenting problems is an important part of the project.

Problem 1. Internet Connectivity After Static IP Configuration

---
After manually configuring the IPv4 settings, Internet connectivity may fail depending on the Kali/NetworkManager configuration.

One workaround used during this lab was:

```bash

sudo nmcli connection modify "Wired connection 1" ipv4.dad-timeout 0
```
The network connection was then restarted/rebooted and connectivity was tested again.

Important: Network interface and connection names may differ between systems. Students should first identify their actual connection name before running an ```nmcli ``` command.

---
Problem 2. VirtualBox VT-x / Virtualization Error
---
The VM initially failed to start because hardware virtualization was disabled in the system firmware/BIOS.

The issue was resolved by:

Restarting the computer.
Entering BIOS/UEFI settings.
Enabling Intel VT-x / hardware virtualization.
Saving the configuration.
Restarting the computer.
Starting the Kali VM again.
After enabling virtualization, the VM started successfully.

---
💡 What I Learned
---
Through this project, I learned how to create and configure a virtual environment for cybersecurity practice.

The most important concepts I learned include:

1. NAT vs NAT Network
A standard NAT configuration and a NAT Network serve different purposes.

A NAT Network allows multiple VMs connected to the same virtual network to communicate with one another while providing network address translation for external connectivity.

This makes it useful for building a multi-machine cybersecurity laboratory.

2. Virtual Machine Networking
I learned how VirtualBox virtual network adapters connect virtual machines to different types of networks and how network configuration affects communication between machines.

3. Static IP Configuration
I learned how to configure and verify IPv4 addressing, subnet masks, gateways, and DNS settings in Kali Linux.

4. VM Snapshots
I learned that a clean snapshot should be created before performing risky or experimental activities.

This provides a known-good recovery point for future cybersecurity exercises.

5. Documentation
I learned that documenting commands, configuration, screenshots, problems, and solutions is an important part of a professional cybersecurity project.

---
🔐 Security & Ethical Use
---
This laboratory is intended strictly for education purposes only.

---
🔗 Tools & Resources
---
7-Zip: https://7-zip.org/download.html <br>
VirtualBox: https://virtualbox.org/wiki/Downloads <br>
Kali Linux: https://kali.org/get-kali

---
👤 Author
---
Garikayi Dziripi <br>
Cybersecurity Professional 00B71 <br>
Linkedin: https://www.linkedin.com/in/garikayidziripi

---
📌 Project Information
---
Program Name: Cybersecurity at Networkwalks | Week: 01 | Project: Cybersecurity & Pentesting Lab Setup | Repository: GitHub

---
