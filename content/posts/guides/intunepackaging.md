---

title: "Packaging Win32 Applications for Intune"
description: "This post outlines how I prepare and deploy Win32 applications via Intune"
publishDate: "17 December 2026"
updatedDate: "17 December 2026"
tags: ["guides", "powershell", "intune"]
pinned: true
---

## Overview

Deploying applications via Intune is annoying, I am going to outline the steps for preparing and deploying in a template format to make it less annoying.

## Preparing and Packaging the Application

# Intune Util
Ensure you have the Intune Utility installed. This is used to package files into an .intunewin file for upload to Intune. https://github.com/Microsoft/Microsoft-Win32-Content-Prep-Tool  

# Working Folder
Create and name a folder to store all relevant files. (scripts, executables, logo images, etc.)

Copy the app installer (.exe, .msi, etc) into the created folder.

# Making the Scripts
The first step is creating the required scripts. Create the following files in the same folder:
a)	install.ps1
b)	uninstall.ps1
c)	detect.ps1
Edit these in your preferred text editor or PowerShell ISE.

# Install Script
Edit install.ps1, which will need to be run to install the application, a basic example for an MSI is:
```powershell
Start-Process msiexec.exe -wait -ArgumentList '/i "application.msi" /qn'
```
EXE example:
```powershell
Start-Process -FilePath ".\install_application.exe" -ArgumentList "/S" -Wait
```

Add any additional arguments/commands required, e.g. moving licensing files/custom configs/etc.

# Uninstall Script

Now edit the uninstall script, this does the opposite and uninstalls the application, MSI example:
```powershell
Start-Process msiexec.exe -wait -ArgumentList '/x "application.msi" /qn'
```
EXE example:
```powershell
Start-Process -FilePath "PATH\TO\APPLICATION\uninstall_application.exe" -ArgumentList "/S" -Wait
```

# Detection Script

The final required script is a detection script. This will be used to determine the ‘installed’ state of an app. A good template for most cases is:

```powershell
$apps = @()
$apps = Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*"
$apps += Get-ItemProperty -Path "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*"
$apps1 = $apps | Where-Object {($_.DisplayName -eq "Application Name")

if((@($apps1).Count -gt 0)){
Write-Host "Application Name was detected"
exit 0
}
#execution should never get this far
Write-Host "Application Name was not detected"
exit 1


For reference, ‘exit 1’ tells Intune the app is not detected and ‘exit 0’ tells Intune the app is detected. 
```

# Back to Packaging

Within the folder created earlier, create a ‘setup’ subfolder. Move your app installer into this folder alongside any other files (custom configs, licensing, etc.) that will be utilized by the install/uninstall scripts. E.g.
```text
C:\WorkingDir\WorkingFolder\setup
```

In the parent folder (WorkingFolder), place all relevant scripts (install, detect, uninstall) as well as a logo image for upload.

Open the ‘Intune Utility’ application. (or launch it in cmd/Powershell)

Input the appropriate paths and press enter, when asked about the catalogue folder press enter again. E.g.
```text
Source Folder:
C:\WorkingDir\WorkingFolder\setup
Setup File:
C:\WorkingDir\WorkingFolder\setup\application.exe (or install.ps1)
Output Folder:
C:\WorkingDir\WorkingFolder (or anywhere else you want the .intunewin output)
```

You should see the generated INTUNEWIN package in the specified folder.

## Deploying the Application (via Intune)

Sign in to your Intune Admin Portal with an account that is assigned Application/Intune/Global Administrator.

Go to Apps > Windows > Create and select Windows app (Win32).

Upload the created .intunewin file.

The rest is self explanatory (assigned groups, minimum OS, etc.). Make sure you use the prepared install.ps1, uninstall.ps1 and detect.ps1 scripts from earlier in the required steps.

## References
https://learn.microsoft.com/en-us/intune/app-management/deployment/create-win32-package