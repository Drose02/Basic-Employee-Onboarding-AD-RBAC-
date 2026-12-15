# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
The problem in this project is about how Northstar Medical Group had an improperly managed Active Directory due to the poor management provided by the Managed Service Provider. Employee accounts, departments, and permissions lacked proper organization, making user access difficult to manage. The IT staff relied on manual processes when assigning user accounts and information. Which increases the risk of mistakes and unwanted access. Putting them at HIPAA risk!

## Solution Overview
I built a new Active Directory domain called NMG.com using Windows Server and Active Directory Domain Services. I created four Organizational Units (OUs) for Finance, HR, IT, and Operations to organize employees by department. I created four corresponding security groups to manage departmental access using a flat Role-Based Access Control (RBAC) model using 15 employees. I assigned them to their correct OUs and Security groups to create a more organized and sercure work environment.
## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Solved a mock ticket where a user was given the incorrect access.
* Documented my steps

