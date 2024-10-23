# Deliverable 8: Linux Domain Join

Install Any Required Packages

Run the following command:

* sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd -y

Discover the Domain

Use the command:

* sudo realm discover your-domain.com

To join the domain.

Execute this code to join:

* sudo realm join your-domain.com

## Verify Domain Membership

Check with:

* realm list


Ensure sssd is running:

* sudo systemctl enable sssd
* sudo systemctl start sssd

## Configure Firewall

Allow necessary services:

* sudo firewall-cmd --permanent --add-service=ldap
* sudo firewall-cmd --permanent --add-service=kerberos
* sudo firewall-cmd --reload

## Test the Setup

Attempt to log in with a domain user:

su - username@your-domain.com

# Deliverable 9: Apache Installation and Firewall Configuration

## Install httpd

Run:

* sudo yum install httpd -y
* Start and Enable httpd Service

Execute:

* sudo systemctl start httpd
* sudo systemctl enable httpd
* Configure Firewall for HTTP and HTTPS

Allow HTTP and HTTPS:

* sudo firewall-cmd --permanent --add-service=http
* sudo firewall-cmd --permanent --add-service=https
* sudo firewall-cmd --reload

Check status:

* sudo systemctl status httpd


Open a web browser and go to:

http://web01-henzly