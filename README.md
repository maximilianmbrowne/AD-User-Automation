
# Watch me build the AD Automation HERE:

https://www.loom.com/share/63c58ba051024afba61316ddb40862b4


# Automating Active Directory User Creation with PowerShell

This lab demonstrates how to automate the creation of Active Directory (AD) users using a PowerShell script inside a Windows Server virtual machine. By the end of the lab, you will have a working script that creates a user with specified attributes and confirms successful creation.

---

## Prerequisites
- A Windows Server Virtual Machine with **Active Directory Domain Services (AD DS)** already installed
- A domain controller configured (e.g., `testing.local`)
- Appropriate administrative privileges
- A folder for storing scripts (e.g., `C:\Scripts`)

---

## Overview
The goal of this lab is to build an automation script in PowerShell that:
1. Accepts user details (First Name, Last Name, Username, Password, Domain)
2. Converts the password into a secure string for Active Directory
3. Creates a new AD user with all provided attributes
4. Prints a confirmation message after completion

---

## Creating the PowerShell Script

### 1. Open PowerShell or a Text Editor
Navigate to your script directory (e.g., `C:\Scripts`) and create a new file named:

**`Create-ADUser.ps1`**

### 2. Script Requirements
Your PowerShell script should include:

#### **User Details**
Variables for:
- First Name  
- Last Name  
- Username  
- Password  
- Domain Name  

#### **Script Logic**
1. **Convert Password to Secure String**  
   Active Directory requires passwords to be stored in a secure-string format.
2. **Create the AD User**  
   Use `New-ADUser` with the necessary attributes.
3. **Print Confirmation Message**  
   Display:  
   `User "<username>" was created successfully.`

*(Your script may resemble the following structure, though exact formatting may vary depending on your configuration.)*

```powershell
# Example structure only – customize variables
$FirstName = "John"
$LastName = "Doe"
$Username = "jdoe"
$Password = "P@ssw0rd123!"
$Domain = "testing.local"

# Convert password to secure string
$SecurePassword = ConvertTo-SecureString $Password -AsPlainText -Force

# Create user
New-ADUser `
    -Name "$FirstName $LastName" `
    -GivenName $FirstName `
    -Surname $LastName `
    -SamAccountName $Username `
    -UserPrincipalName "$Username@$Domain" `
    -AccountPassword $SecurePassword `
    -Enabled $true

# Print confirmation
Write-Host "User '$Username' was created successfully."
```
## Running the Script

### 1. Open PowerShell
Ensure you launch **PowerShell as Administrator**.

### 2. Navigate to the Script Directory
```powershell
cd C:\Scripts
```
### 3. Allow Script Execution (Temporary Bypass)
```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```
### 4. Run the Script
```powershell
.\Create-ADUser.ps1
```

# Verifying User Creation

## 1. Confirm Powershell Output
After Execution, ensure the following confirmation message appears:
User "username" was created successfully.

## 2. Verify in Active Directory

- Open **Active Directory Users and Computers**
- Navigate to your domain (e.g., `testing.local`)
- Select the **Users** container (or whichever OU your script targets)
- Confirm that the new user is listed


## Completion

You have successfully:

- Executed the AD user creation PowerShell script  
- Verified script output  
- Confirmed user creation within Active Directory  

Your automated user provisioning process is now working as expected.





