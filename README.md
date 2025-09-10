# Windows Workstation Automation Script

A modular and parameterized PowerShell script designed to automate common system administration tasks for network workstations. This script demonstrates core DevOps principles by streamlining IT operations, reducing manual errors, and ensuring consistent execution of routine tasks.

## 🚀 Features

- **🔍 System Health Check**: Retrieves detailed system information (OS Version, CPU, Memory, Disk Space) from local or remote computers.
- **🔄 Service Management**: Safely restarts specified services on remote workstations with status checks.
- **👥 User Account Management**: Creates new local user accounts with secure password handling.
- **🎯 Modular Design**: Functions are separated for clarity, reusability, and easy maintenance.
- **🛡️ Error Handling**: Includes robust error checking and user-friendly feedback for reliable operation.

## 🛠️ Built With

- **PowerShell 5.1+**
- WMI (Windows Management Instrumentation)
- Active Directory Module (implicit for remote management)

## 📦 Usage

The script is run from a PowerShell terminal with administrative privileges.

### Syntax
```powershell
.\NetworkWorkstationManagement.ps1 -Task <TaskName> [-ComputerName <ComputerName>] [-ServiceName <ServiceName>] [-Username <Username>] [-Password <Password>] [-Description <Description>]
```

### Options & Parameters
| Parameter       | Description                                                                 | Mandatory For        |
|-----------------|-----------------------------------------------------------------------------|----------------------|
| `-Task`         | Task to perform: `SystemInfo`, `RestartService`, `CreateUser`               | All                 |
| `-ComputerName` | Name of the target computer. Defaults to local machine.                     | `SystemInfo`, `RestartService` |
| `-ServiceName`  | Name of the service to restart (e.g., `Spooler`).                           | `RestartService`     |
| `-Username`     | Username for the new local account.                                         | `CreateUser`         |
| `-Password`     | Password for the new local account.                                         | `CreateUser`         |
| `-Description`  | Description for the new account.                                            | Optional             |

### Examples

1. **Retrieve system information for the local machine:**
   ```powershell
   .\NetworkWorkstationManagement.ps1 -Task SystemInfo
   ```

2. **Restart the Spooler service on a remote computer:**
   ```powershell
   .\NetworkWorkstationManagement.ps1 -Task RestartService -ComputerName "RemotePC01" -ServiceName "Spooler"
   ```

3. **Create a new local user account:**
   ```powershell
   .\NetworkWorkstationManagement.ps1 -Task CreateUser -Username "JohnDoe" -Password "P@ssw0rd123!" -Description "New IT Staff"
   ```

## 📁 Project Structure

```
windows-workstation-automation/
├── NetworkWorkstationManagement.ps1  # Main script file
└── README.md                         # This file
```

## ✨ Why This Project?

This project was developed as part of my Windows Client Administration course, where it **achieved a grade of 95%**. It represents my passion for automation and infrastructure-as-code principles. While focused on on-premise workstations, the core concepts of **writing reusable, secure, and automated scripts** are directly transferable to cloud environment management using tools like Terraform, AWS CLI, and Azure PowerShell.

## 🔮 Future Enhancements

- Integrate with Azure Active Directory for hybrid environment management.
- Convert functions into a proper PowerShell module for better distribution.
- Add logging functionality to a file or event log.
- Integrate with a CI/CD pipeline for script validation.

## 📄 License

This project is for educational and portfolio purposes.
