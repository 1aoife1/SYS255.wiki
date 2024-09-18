Tech Journal Entry: Lab02 - AD DS and DNS
Date: 9/18/2024

**## Overview**
In this lab, I configured Active Directory Domain Services (AD DS) and Domain Name System (DNS) on a Windows Server 2019 virtual machine. This setup serves as a foundational element for managing network resources in a Windows environment.

**## Objectives**
Install and configure AD DS.
Set up DNS to support the Active Directory environment.
Join a workstation to the newly created domain.

## **Key Concepts Learned**

**Active Directory Domain Services (AD DS):**

AD DS is a directory service that facilitates the management of users, computers, and other resources in a networked environment. It provides authentication and authorization services.

## Domain Name System (DNS):

DNS translates human-readable domain names (like yourname.local) into IP addresses. In Windows environments, DNS is crucial for the functionality of AD DS, allowing devices to locate each other easily.

## Domain Controller:

A server that runs AD DS and manages the security authentication requests from users and computers within the domain. In this lab, the server ad01-yourname serves as the Domain Controller.
Forward and Reverse Lookup Zones:

Forward Lookup Zones are used to resolve hostnames to IP addresses. In contrast, Reverse Lookup Zones allow for the resolution of IP addresses back to hostnames, enhancing network management and troubleshooting.

## DSRM Password:

The Directory Services Restore Mode (DSRM) password is used for recovery purposes. It’s critical for maintaining directory integrity in case of system failures.

**## Tasks Completed**

## Initial Configuration:

Set the server's IP address to 10.0.5.5, configured the subnet mask, gateway, and DNS settings.
Changed the computer name to ad01-yourname.

## Installing AD DS Role:

Used the Server Manager to add the Active Directory Domain Services role and promote the server to a Domain Controller.

## Domain Creation:

Created a new forest with the domain name yourname.local.

## DNS Setup:

Configured DNS to ensure internal name resolution.
Added A and PTR records for fw01 and ad01, allowing hostname resolution across the network.
User Management:

Created a Domain Administrator account and a non-privileged user account for future logins.
Workstation Configuration:

Configured wks01 to use the new DNS server 10.0.5.5 to facilitate domain joining.
Successfully joined wks01 to the domain yourname.local.
Verification:

Used nslookup to verify DNS functionality and confirmed that I was logged in as a domain user.

**## Conclusion**
This lab enhanced my understanding of integrating DNS with Active Directory, setting up a Domain Controller, and managing domain user accounts. The practical experience of configuring these services provided valuable insight into the role of DNS in network management, especially in a Windows Server environment.

## Terms Introduced
Active Directory Domain Services (AD DS)
Domain Controller
Forward and Reverse Lookup Zones
DSRM Password