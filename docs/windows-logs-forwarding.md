# Windows Log Forwarding to Splunk

### Overview

This guide explains how to forward Windows event logs and Sysmon logs from the Windows target machine to the Splunk server using Splunk Universal Forwarder.

### Steps

1. Download Splunk Universal Forwarder
    1. Go to the Splunk download page.
    2. Download the Windows version of Splunk Universal Forwarder.
    3. Transfer the installer to your Windows VM.
2. Install Splunk Universal Forwarder
    1. Run the installer as Administrator.
    2. During installation, enter:
        - Splunk Server IP
        - Receiving Port: 9997
    3. Set a username and password for the forwarder.
    4. Complete the installation and start the service.
3. Install Sysmon for Detailed Logs
    - Install it from apps section via Splunk Dashboard or Admin session.
4. Configure Log Forwarding Inputs
    - Open the Splunk Universal Forwarder folder and configure inputs to monitor:
        - Windows Event Logs
        - Sysmon logs
    - To add log inputs, go to:
        ```bash
        C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
        ```
    - Add entries like:
        ```bash
        [WinEventLog://Security]
        disabled = 0

        [WinEventLog://System]
        disabled = 0

        [WinEventLog://Application]
        disabled = 0

        [WinEventLog://Microsoft-Windows-Sysmon/Operational]
        disabled = 0
        ```
5. Enable Receiving on Splunk Server
    - On Splunk Enterprise :
        1. Go to Settings → Data Inputs
        2. Open "Forwarded Data"
        3. Enable receiving on port 9997
        4. Confirm the status is active.
6. Verify Forwarding :
    - On Splunk :
        1. Open Search & Reporting
        2. Run:
            ```bash
            index=* host=<Windows_VM_Name
            ```
        3. Check if logs appear.
        4. Generate a test event on Windows (failed login, open app) and check again.

## Result

Windows machine is successfully forwarding Security, System, Application, and Sysmon logs to the Splunk SIEM for monitoring and detection.