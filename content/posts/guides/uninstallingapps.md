---

title: "Uninstalling Applications Silently with Powershell"
description: "This post outlines how I use Powershell to uninstall applications depending on their type"
publishDate: "17 December 2026"
updatedDate: "17 December 2026"
tags: ["guides", "powershell"]
pinned: true
---

## Overview

When using Powershell / Scripts / Remote Management, uninstallations are often best managed using their registy entries under:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall
```

This can be easily managed / deployed using .ps1 scripts.

NOTE: Confirm proper uninstall instructions with vendor documentation, these scripts are templates only.

## MSI Apps

MSI apps are easy, just fetch their GUID and define the silent arguments.

# Query
```powershell
Get-ChildItem -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall", "HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall" -ErrorAction SilentlyContinue | 
Get-ItemProperty | 
Where-Object { $_.DisplayName -like "*App Name*" } | 
Select-Object DisplayName, DisplayVersion, UninstallString | 
Format-Table -AutoSize
```

# Uninstall
```powershell
$guid = Get-ChildItem -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall", "HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall" |
Get-ItemProperty |
Where-Object { $_.DisplayName -eq "App Name" } |
Select-Object -ExpandProperty PSChildName

if ($guid) {
$params = "/x $guid /qn"

Start-Process -FilePath "msiexec.exe" -ArgumentList $params -Wait
}
```

## Appx / Windows Store Apps

Appx / Windows Store apps are even easier.

# Query
```powershell
$Appx = @(
    "*App Name*"
    "*App Name2 (optional)*"
)

foreach ($App in $Appx) {
Get-AppxPackage -Name $App -AllUsers
}
```

# Uninstall
```powershell
$Appx = @(
    "App Name"
    "App Name2 (optional)"
)

foreach ($App in $Appx) {
Get-AppxPackage -Name $App -AllUsers | Remove-AppxPackage -AllUsers
}
```

## References
https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/msiexec  
https://learn.microsoft.com/en-us/windows/win32/msi/uninstall-registry-key  
https://learn.microsoft.com/en-us/powershell/module/appx/get-appxpackage?view=windowsserver2025-ps  