# 📜 Setup-Guide for LAB

- Below we have different things to keep in mind before you do the lab setup ! Remember to make them ready before you go for it !

# 📃 Lab Requirements

### Hardware

- Laptop/PC with 8 GB RAM (16 GB recommended)
- 50–70 GB free disk space
- CPU with virtualization enabled (Intel VT-x / AMD-V)

### Software

- VirtualBox (or VMware Workstation)
- Windows 10/11 ISO – target machine
- Kali Linux ISO – attacker machine
- Splunk Enterprise (Free – 500MB/day)
- Splunk Universal Forwarder
- Sysmon (for detailed Windows logging)

### Network

- Internet connection for downloads
- VM Adapter set to Internal Network or NAT + Host-Only

### System Access

- Administrator rights on host & Windows VM
- GitHub account for documentation storage

**Note** → These are the minimum tools & specs needed to run the SIEM home lab successfully.

# VM Setup

### Windows Target Machine

- OS: Windows 10 / 11
- RAM: 2–4 GB
- CPU: 2 cores
- Disk: 20 GB
- Purpose: Victim system to collect Event Logs & Sysmon logs
- Install:
     - Splunk Enterprise/ Server
     - Sysmon

### Kali Linux Attacker Machine

- OS: Kali Linux
- RAM: 2–4 GB
- CPU: 2 cores
- Disk: 15–20 GB
- Purpose: Generate attack traffic
- Tools used:
    - msfvenom
    - msfconsole

**Note** → All 2 virtual machines are connected on the same internal network for real-time log collection and attack monitoring.

### Network configuration (NAT / Internal LAN)

<img width="1920" height="1020" alt="Image" src="https://github.com/user-attachments/assets/b0ba007e-b1e3-4c69-b78a-2d1a799a7691" />

### Installing Splunk Enterprise

📌 Check this Guide [Install Splunk Enterprise](https://youtu.be/FfY8C60yTcU?si=61py2pEibcDiylRn)

### Connecting Windows Logs → Splunk

- Download Splunk Universal Forwarder on the Windows VM.
- Install forwarder and during setup enter Splunk Server IP + port 9997.
- Start the forwarder service.
- Install Sysmon on Windows to generate detailed security logs.
- Configure Splunk forwarder to monitor:
    - Windows Event Logs
    - Sysmon logs
- On Splunk server, enable Receiving on port 9997.
- Confirm that data is showing in Splunk by searching
    ```bash
    index=* host="windows-host-name-here"
    ```
- Validate live events appearing in Splunk dashboard/search view.

### Basic verification steps (logs appearing in Splunk)

- Open Splunk Web (http://<splunk-ip>:8000).
- Go to Search & Reporting app.
- Run:
    ```bash
    index=* host="windows-host-name-here"
    ```
- Confirm Windows event logs are displayed.
- Check recent timestamps to verify real-time ingestion.
- Trigger a test action on Windows (login failure / open app).
- Re-run search and confirm new events appear.

### Screenshots for Proof

👩🏻‍💻 Available on this link 🔗 [Screenshots]()