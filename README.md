# Active Directory & PowerShell Automation Lab

## Phase 1: Active Directory Provisioning & Scripted Deployment

### Objective

To design, provision, and configure a cloud-based Windows Server environment, establishing a root domain architecture and automating the bulk creation of employee identities. This phase focuses on transitioning manual system administration tasks into an automated, scalable workflow.

### Tech Stack & Tools

- **Cloud Platform:** Microsoft Azure (IaaS)
- **OS:** Windows Server 2022 Datacenter
- **Services:** Active Directory Domain Services (AD DS), DNS
- **Scripting:** PowerShell ISE

---

## Architecture & Deployment Steps

### 1. Cloud Infrastructure Provisioning

- Deployed a Windows Server 2022 virtual machine (`DC1`) within the Azure Central US region.
- Navigated Azure compute quota constraints by identifying and allocating an AMD-based `Standard_B2als_v2` instance to successfully meet the minimum hardware requirements for a domain controller.
- Secured remote access via RDP and configured network profiles for internal lab communication.

<img width="950" alt="SCR-20260717-levo" src="https://github.com/user-attachments/assets/0627a9d6-98fa-4bdf-b7d2-78fbd2246e6" />

### 2. Domain Controller Promotion

- Installed the Active Directory Domain Services (AD DS) server role.
- Promoted the standalone server to a root Domain Controller, establishing a new enterprise forest structure (`adlab.local`).
- Configured Directory Services Restore Mode (DSRM) credentials for disaster recovery and validated local DNS delegation.

<img width="800" alt="SCR-20260717-lizq" src="https://github.com/user-attachments/assets/016938f6-abca-453f-847e-827ccabdb0cf" />

### 3. PowerShell Automation (Identity Management)

- Engineered a custom PowerShell script to automate the creation of a new Organizational Unit (`Lab_Employees`).
- Generated 100 unique employee identities by programmatically parsing arrays of standardized first and last names.
- Automated the assignment of standard naming conventions (e.g., `jsmith1`), user principal names (UPNs), and default secure passwords.
- Eliminated the need for manual data entry, transforming a highly repetitive administrative task into a fast, single-click deployment.

<img width="800" alt="SCR-20260717-nuru" src="https://github.com/user-attachments/assets/6989319d-e0cb-453f-847d-bdc189c6ad01" />

---

## Challenges & Troubleshooting: "The Birthday Paradox"

- **The Problem:** During the execution of the bulk-user script, Active Directory threw a failure error: `"An attempt was made to add an object to the directory with a name that is already in use."` Because the script generated 100 users from a limited pool of 15 first and 15 last names, the statistical probability of creating a duplicate Display Name (e.g., two users named `"Joseph Anderson"`) was mathematically high.
- **The Solution:** To prevent data collisions from crashing the deployment, the PowerShell script was designed with robust `try/catch` error handling. When Active Directory structurally rejected the duplicate name, the script gracefully caught the exception, logged the failure in red to the console, and immediately proceeded to the next loop. This ensured continuous execution of the automation process without manual intervention.

## The Final Result

<img width="800" alt="SCR-20260717-nvfj" src="https://github.com/user-attachments/assets/1a835774-b089-4ba7-8882-2663ee6ad865" />
