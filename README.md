# Active Directory & PowerShell Automation Lab

I spun up a Windows Server 2022 VM in Azure, promoted it to a root Domain Controller, and wrote a PowerShell script to bulk-create 100 Active Directory user accounts instead of adding them by hand.

## Stack

- **Cloud:** Microsoft Azure (Central US)
- **OS:** Windows Server 2022 Datacenter
- **Services:** Active Directory Domain Services (AD DS), DNS
- **Scripting:** PowerShell ISE

## Setup Steps

### 1. Azure VM (`DC1`)

I deployed a Windows Server 2022 VM named `DC1` in Azure Central US. My subscription hit a vCPU quota limit on the default Intel sizes, so I switched to an AMD `Standard_B2als_v2` instance, enabled RDP for remote access, and configured the network profile for internal lab traffic.

![Azure VM DC1 deployment](docs/screenshots/01-azure-vm-dc1.png)

### 2. Promoting `DC1` to Domain Controller

I installed the Active Directory Domain Services (AD DS) role, promoted `DC1` to a root Domain Controller for a new forest (`adlab.local`), set the DSRM recovery password, and verified local DNS delegation.

![AD DS forest promotion](docs/screenshots/02-ad-ds-promotion.png)

### 3. Bulk User Creation with PowerShell

I wrote a PowerShell script in PowerShell ISE to create a `Lab_Employees` Organizational Unit and populate it with 100 user accounts by combining arrays of 15 first names and 15 last names. The script sets each user's samAccountName (like `jsmith1`), UPN, and default password automatically.

![PowerShell bulk user script](docs/screenshots/03-powershell-bulk-users.png)

### Duplicate Name Collisions ("The Birthday Paradox")

With 100 users drawn from 15 first names and 15 last names (225 combinations), collisions were guaranteed. Whenever the script generated a Display Name that already existed (e.g., two `Joseph Anderson`s), AD threw:

`An attempt was made to add an object to the directory with a name that is already in use.`

I wrapped the `New-ADUser` call in a `try/catch` block so duplicates print a red warning to the console and the loop keeps going instead of crashing partway through.

### Result

![Active Directory Users and Computers showing Lab_Employees](docs/screenshots/04-ad-users-result.png)
