
**Lab 01 - Virtual Firewall and Windows 10 Configuration**

Lab Overview
In this lab, the goal was to set up a small enterprise network, configure a firewall, and establish a connection between a Windows 10 workstation and the Internet. This lab serves as the foundation for building and managing networks and will be referenced in future exercises.

Objectives Achieved
Understanding the Lab Environment:

Familiarized with the virtual environment and tools used (VMWare vSphere).
Firewall Configuration:

Configured the PfSense firewall (fw01) with the correct network interfaces and IP addresses.
Ensured that the WAN and LAN interfaces were properly assigned and configured.
Windows 10 Configuration:

Configured a Windows 10 workstation (wks01) to be on the correct network segment.
Set up a new local administrator account and renamed the workstation.
Network Testing:

Verified internet connectivity and network configuration through various tests and screenshots.
Detailed Notes and Observations
PfSense Firewall Configuration (fw01):

Interface Assignment: Successfully reassigned network interfaces to ensure that the first interface (em0) was for WAN and the second interface (em1) was for LAN.
IP Address Configuration:
WAN IP: Configured with the specific IP address provided in the course materials.
LAN IP: Set to 10.0.5.2 with no DHCP and no upstream gateway.

Firewall Adjustments:
Configured DNS settings and allowed traffic from private networks via WAN.
Set the hostname to fw1-yourfirstname and the domain to yourfirstname.local.
Windows 10 Configuration (wks01):

Network Settings:
Adjusted the VMWare Network Configuration to ensure the VM was on the correct LAN segment.

System Configuration:
Changed the hostname to wks01-yourfirstname.
Created a new local administrator account for ongoing use.

Network Testing:
Verified connectivity to the internet and local network.
Testing and Deliverables:

Ping Test (fw01): Successfully pinged champlain.edu from the firewall.
PowerShell Commands (wks01):
Executed whoami, hostname, ping -n 1 google.com, and ipconfig commands; provided screenshots of the outputs.

Web Navigation Test (wks01):
Successfully navigated to champlain.edu using Chrome, with a screenshot showing the Virtual Machine Name banner.

Tracert Command (wks01):
Ran tracert to champlain.edu with a maximum of three hops; provided a screenshot of the command and its output.