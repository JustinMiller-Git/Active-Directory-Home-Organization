# Active-Directory-Home-Organization
Using Server Manager tools I was able to create my own Active Directory Home Lab! The organization is called the 2XER Organization which is a fitness company focused on health and wellness. You will see how I break down every step along the way within this Github.

## Lab Overview 
My goal was to create two virtual machines, one host machine and one client machine. The main focus was to create three different Organizational Groups with security groups which contained IT, HR, and a Sales team. I wanted to practice my skills of adding restrictions onto different accounts, maximum login attempts before being signed out and file sharing using the drive file feature within group policy management.

## My Lab Environment 
**Hypervisor:** Oracle Virtualbox to create my domain and client machine.
**Domain Controller:** VirtualMachine1, using Windows Server 2022 Standard Evolution (Desktop Experience)
**Client:** My client machine was joined together using corp.local as my domain controller.
**Domain:** corp.local 
**Network:** For our network we used an Internal Network, issues happend using NAT Network as my virtual machines had a hard time communicating even with trouble shooting. 
**Domain Controller IP:** 10.0.2.15 (As this is our domain we want to make sure this is static
**Client IP:** 10.0.2.16 (Static network only because this is an Internal Network)
**DNS:** This is an Active Directory DNS which is integrated within our system on our domain controller.

## What I built with Server Manager 

- Using Windows Sever 2022 I promoted my first virtual machine to our domain controller.
- Created Organizational Units for IT, HR, and Sales under a top-level organization OU
- Created user accounts for each department and specific security groups. HR and Sales users had added restrictions that forced password change upon first log in.
- Configured Group Policy Objects (GPOs)
- HR and Sales restriction blocking Control Panel and PC Settings
- Domain password policy: minimum length, complexity, maximum age, password history
- Account lockout policy: If a user enters a password incorrect up to 5 times, they will be locked out.
- Created shared folders that only can be accessed by our IT group using our client machine.
- Paired client machine to our domain machine, to enforce all updates to our client we will use gpupdate /force to update our Computer and User configuration settings. 

## Confirmation on our changes

- By logging into our HR and Sales accounts we can see restricted access
- Confirmed HR and Sales accounts are blocked from Control Panel and PC Settings by Group Policy
- Signing into any IT member on our OU we are allowed to view Shared and IT-Only folders on a hidden network.
- To confirm our DNS resolution I used command line and the `nslookup corp.local` command which then returned our domain controller address.

## Issues I faced within my lab.

- Diagnosed networking issues between NAT Network and Internal Network ultimately deciding to use Internal Network being that this is only a local test lab. 
- Corrected static IP and subnet mask configuration on our domain controller
- Fixed client DNS configuration to point to the domain controller
- NetBIOS logon format gave me issues which resulted in using domain join authentication using the UPN user format (`username@corp.local`)
- Used `ipconfig`, `ping`, and `nslookup` to isolate network, DNS, and authentication failures. This gave me in-depth knowledge on how to break a project and fix it. 

## Skills Demonstrated

- Active Directory, AD DS, Windows Server 2022, Group Policy Management, DNS, TCP/IP, VirtualBox, OU Administration, User and Group Management, Share Permissions, Network Troubleshooting, Drive File configuation.

## Screenshots

Screenshots showing my lab work are readily available within our `screenshots` folder.
