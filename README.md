# Windows Server Infrastructure Project: Active Directory Enterprise Build

Team 2's lab for the Cloud Architecture Track: a Windows Server environment built around a forest root and a child domain, covering the core administration tasks of the MCSA track from domain controller promotion to Group Policy, DNS and IIS.

## Team

- Mahmoud El-Sheikh
- Esraa Ahmed
- Ahmed Fawzy
- Eslam Nasser
- Fady Yacoub

Supervised by Eng. Mohamed Abo Sehly.

## Environment overview

Ten VMware virtual machines on one public 10.102.94.0/24 network, mask 255.255.255.0. The segment carries outside traffic and is not private to the team, so the machines reach the internet as any other host on it does.

Each machine is a VMware virtual machine, and the whole lab rebuilds on any host running VMware Workstation.

- **Two domains.** ITI.LOCAL is the forest root, created on DC1. Alex.ITI.LOCAL is the child domain on ALEX, joined to it by an automatic two-way trust.
- **Four domain controllers.** DC1 and DC2 writable in ITI.LOCAL, RODC holding a read-only copy of the directory, ALEX the child domain controller.
- **One member server.** WEB runs IIS for both sites and serves the backups over FTP.
- **Five clients.** PC2 joined to the child domain, the other four to ITI.LOCAL.
- **Addressing over DHCP**, not a manual setting; the address each machine held is recorded below. Domain-joined machines use DC1 (10.102.94.131) for DNS, the RODC also points at itself, and PC4 points at DC1.

## Machines

| Machine | Address | Role | Owner |
| --- | --- | --- | --- |
| DC1 | 10.102.94.131 | Primary domain controller, DNS, forest root | Mahmoud El-Sheikh |
| DC2 | 10.102.94.120 | Additional domain controller | Esraa Ahmed |
| RODC | 10.102.94.30 | Read-only domain controller | Fady Yacoub |
| ALEX | 10.102.94.252 | Child domain controller, DNS | Eslam Nasser |
| WEB | 10.102.94.182 | IIS web server, FTP | Ahmed Fawzy |
| PC1 | 10.102.94.81 | Client, ITI.LOCAL | Mahmoud El-Sheikh |
| PC2 | 10.102.94.150 | Client, Alex.ITI.LOCAL | Eslam Nasser |
| PC3 | 10.102.94.194 | Client, ITI.LOCAL | Fady Yacoub |
| PC4 | 10.102.94.166 | Client, ITI.LOCAL, local user7 | Ahmed Fawzy |
| PC5 | 10.102.94.156 | Client, ITI.LOCAL | Esraa Ahmed |

WEB keeps the hostname Windows generated at installation, WIN-UEE3IM65OHT, and runs Windows Server 2025; the servers all run Windows Server 2022, and the five clients run Windows 10.

## What the build demonstrates

### DC1: forest root domain and DNS

The first domain controller of a new forest, ITI.LOCAL: promotion, DNS with the web1.com and web2.com forward zones, the zone transfer of web2.com to the child domain, and the roaming profile that follows abas between PC1 and PC2.

### DC2: additional domain controller and Group Policy

A second writable controller in ITI.LOCAL carrying users 1 to 3: logon hours refusing user1 on a Wednesday, Remote Desktop for user2 without Domain Admin rights, desktop restrictions blocking Control Panel and removable storage for user3 and user4 while leaving user5 unrestricted, and a PowerShell 7.6.6 package assigned to user3.

### RODC: read-only domain controller

A filtered read-only copy of the directory: user8 logs on to the RODC only, can shut it down and cannot create users; user9's password is cached there through the password replication policy.

### ALEX: child domain and secondary DNS

The child domain Alex.ITI.LOCAL and its automatic parent-child trust, a secondary copy of web2.com on ALEX so the zone answers locally, and user6 signing in across both domains.

### Web server and FTP

IIS hosting web1.com and web2.com with an HTTPS binding on a self-signed certificate, an FTP site rooted at the backup folder, and local account user7 on PC4 administering the server remotely and pulling the backups.

### Verification

Fourteen tests, one per requirement, each with the result it must produce.

## How the document is organised

The document follows the order in which the environment was built. Each section states the requirement, the steps that satisfy it, the evidence already captured and the screenshots still to be taken, so a section reads as a build log and as a checklist at once. Where a step needs correcting, or the evidence does not yet prove the requirement, the document says so in place rather than presenting it as done.

Section 7, Verification, is the script for the final walkthrough: all fourteen requirements in a numbered matrix, each with its test and expected result. Appendix A is the screenshot checklist, forty-one captures with their file names, what each must show and whether it is supplied. Appendix B records the build order, each step with the machine it runs on and the steps it depends on.

## What is in this repository

- The Word document, the source the report is written in.
- The PDF export of the same document.
- The screenshots referenced throughout the document and listed in Appendix A.
- The explainer video walkthrough.
