---

title: "Intune Custom Managed Installer"
description: "This post outlines how I created a WDAC Managed Installer using a Win32 App via Intune"
publishDate: "15 December 2026"
updatedDate: "15 December 2026"
tags: ["guides", "intune"]
pinned: true
---

## Overview

This guide outlines a workaround method to configure a 'Managed Installer' as part of a WDAC policy, via a Win32 Intune application.

Intune is annoying and only lets you toggle itself as a 'Managed Installer', and the CSP/OMA-URI profiles don't work (for a reason I can't remember).

For this example, we will be appending 'Chocolatey' as a Managed Installer to an existing and currently deployed WDAC config.

## Creating the XML

This could be wrong, I'm going off my memory on how I did it last time. If it's doesn't work, find a guide somewhere else as this should be well documented.

1. Create a XML base policy using the 'Chocolatey' installer.

```powershell
Get-ChildItem "C:\Path\To\Chocolatey.exe" | Get-AppLockerFileInformation | New-AppLockerPolicy -RuleType Publisher, Hash -User Everyone -Xml > C:\Path\To\Chocolatey.xml 
```

2. Open the generated XML in a text editor (VScode, Notepad, etc.)

3. Locate the line which looks similar to below.

```xml
<RuleCollection Type="Exe" EnforcementMode="Disabled">
```

4. Change 'Type' from "Exe" to "ManagedInstaller". Change 'EnforcementMode' to "Enabled". It should now look like this.

```xml
<RuleCollection Type="ManagedInstaller" EnforcementMode="Enabled">
```

5. Because WDAC is annoying, there must be atleast one RuleCollection for a "Exe" and a "Dll" for the policy to be valid. Make sure this structure is present in the .xml. For example:

```xml
  <RuleCollection Type="Exe" EnforcementMode="AuditOnly">
    <FilePathRule Id="921cc481-6e17-4653-833b-d80a1ac7206b" Name="Dummy Rule" Description="" UserSid="S-1-1-0" Type="Path">
      <Conditions>
        <FilePathCondition Path="%OSDRIVE%\DummyPath\*" />
      </Conditions>
    </FilePathRule>
    <RuleCollectionExtensions>
      <ThresholdExtensions>
        <ServicesExtension Mode="AuditOnly" />
        <SystemAppsExtension Mode="AuditOnly" />
      </ThresholdExtensions>
    </RuleCollectionExtensions>
  </RuleCollection>
  <RuleCollection Type="Dll" EnforcementMode="AuditOnly">
    <FilePathRule Id="a21cc481-6e17-4653-833b-d80a1ac7206b" Name="Dummy Rule" Description="" UserSid="S-1-1-0" Type="Path">
      <Conditions>
        <FilePathCondition Path="%OSDRIVE%\DummyPath\*" />
      </Conditions>
    </FilePathRule>
  </RuleCollection>
```

6. Package the created XML into an .intunewin for upload to Intune.

## Example XML

Here is an example of what a finished XML looks like (In this case, for Autodesk installers instead of Chocolatey).

```xml
<AppLockerPolicy Version="1">
  <RuleCollection Type="Dll" EnforcementMode="AuditOnly">
    <FilePathRule Id="86f235ad-3f7b-4121-bc95-ea8bde3a5db5" Name="Dummy Rule" Description="" UserOrGroupSid="S-1-1-0" Action="Deny">
      <Conditions>
        <FilePathCondition Path="%OSDRIVE%\ThisWillBeBlocked.dll" />
      </Conditions>
    </FilePathRule>
    <RuleCollectionExtensions>
      <ThresholdExtensions>
        <Services EnforcementMode="Enabled" />
      </ThresholdExtensions>
      <RedstoneExtensions>
        <SystemApps Allow="Enabled" />
      </RedstoneExtensions>
    </RuleCollectionExtensions>
  </RuleCollection>
  <RuleCollection Type="Exe" EnforcementMode="AuditOnly">
    <FilePathRule Id="9420c496-046d-45ab-bd0e-455b2649e41e" Name="Dummy Rule" Description="" UserOrGroupSid="S-1-1-0" Action="Deny">
      <Conditions>
        <FilePathCondition Path="%OSDRIVE%\ThisWillBeBlocked.exe" />
      </Conditions>
    </FilePathRule>
    <RuleCollectionExtensions>
      <ThresholdExtensions>
        <Services EnforcementMode="Enabled" />
      </ThresholdExtensions>
      <RedstoneExtensions>
        <SystemApps Allow="Enabled" />
      </RedstoneExtensions>
    </RuleCollectionExtensions>
  </RuleCollection>
  <RuleCollection Type="ManagedInstaller" EnforcementMode="AuditOnly">
    <FilePublisherRule Id="2ceec3e1-094e-484b-9387-2955597913a4" Name="SETUP.EXE version 1.0.0.0 exactly in AUTODESK INSTALLER from O=AUTODESK, INC., L=SAN FRANCISCO, S=CALIFORNIA, C=US" Description="" UserOrGroupSid="S-1-1-0" Action="Allow">
      <Conditions>
        <FilePublisherCondition PublisherName="O=AUTODESK, INC., L=SAN FRANCISCO, S=CALIFORNIA, C=US" ProductName="AUTODESK INSTALLER" BinaryName="SETUP.EXE">
          <BinaryVersionRange LowSection="*" HighSection="*" />
        </FilePublisherCondition>
      </Conditions>
    </FilePublisherRule>
    <FilePublisherRule Id="3cf97403-1b4a-4492-8e70-98436cf78983" Name="MICROSOFT.MANAGEMENT.SERVICES.INTUNEWINDOWSAGENT.EXE version 1.37.200.8 exactly in MICROSOFT INTUNE from O=MICROSOFT CORPORATION, L=REDMOND, S=WASHINGTON, C=US" Description="2" UserOrGroupSid="S-1-1-0" Action="Allow">
      <Conditions>
        <FilePublisherCondition PublisherName="O=MICROSOFT CORPORATION, L=REDMOND, S=WASHINGTON, C=US" ProductName="*" BinaryName="MICROSOFT.MANAGEMENT.SERVICES.INTUNEWINDOWSAGENT.EXE">
          <BinaryVersionRange LowSection="1.37.200.8" HighSection="*" />
        </FilePublisherCondition>
      </Conditions>
    </FilePublisherRule>
    <FilePublisherRule Id="599b7d7e-07e8-4a1f-80df-5d942670a788" Name="SETUP.EXE version 16.0.3.14414 exactly in AUTODESK LICENSING from O=AUTODESK, INC., L=SAN FRANCISCO, S=CALIFORNIA, C=US" Description="" UserOrGroupSid="S-1-1-0" Action="Allow">
      <Conditions>
        <FilePublisherCondition PublisherName="O=AUTODESK, INC., L=SAN FRANCISCO, S=CALIFORNIA, C=US" ProductName="AUTODESK LICENSING" BinaryName="SETUP.EXE">
          <BinaryVersionRange LowSection="*" HighSection="*" />
        </FilePublisherCondition>
      </Conditions>
    </FilePublisherRule>
  </RuleCollection>
  <RuleCollection Type="Msi" EnforcementMode="AuditOnly">
    <FilePathRule Id="4833728f-cf7e-4797-a847-c979e29b597a" Name="Allow all Windows Installer files" Description="Allows all Windows Installer files." UserOrGroupSid="S-1-1-0" Action="Allow">
      <Conditions>
        <FilePathCondition Path="*" />
      </Conditions>
    </FilePathRule>
  </RuleCollection>
  <RuleCollection Type="Script" EnforcementMode="AuditOnly">
    <FilePathRule Id="4a4170c6-feb8-44f6-bebf-78a319f197fe" Name="Allow everyone to run all scripts located in the Program Files folder" Description="Allows members of the Everyone group to run scripts that are located in the Program Files folder." UserOrGroupSid="S-1-1-0" Action="Allow">
      <Conditions>
        <FilePathCondition Path="%PROGRAMFILES%\*" />
      </Conditions>
    </FilePathRule>
    <FilePathRule Id="8f42d1d3-5f29-469d-8f37-6f01f6c3b2f4" Name="Allow everyone to run all scripts located in the Windows folder" Description="Allows members of the Everyone group to run scripts that are located in the Windows folder." UserOrGroupSid="S-1-1-0" Action="Allow">
      <Conditions>
        <FilePathCondition Path="%WINDIR%\*" />
      </Conditions>
    </FilePathRule>
    <FilePathRule Id="ed97d0cb-15ff-430f-b82c-8d7832957725" Name="All scripts" Description="Allows members of the local Administrators group to run all scripts." UserOrGroupSid="S-1-5-32-544" Action="Allow">
      <Conditions>
        <FilePathCondition Path="*" />
      </Conditions>
    </FilePathRule>
  </RuleCollection>
  <RuleCollection Type="Appx" EnforcementMode="NotConfigured" />
</AppLockerPolicy>
```

## Intune App Deployment

Now that you have an .intunewin file containing the .xml with the 'Managed Installer'. You can create the Win32 app on Intune.

Install Script: (merges the crafted XML with the active policy)

```powershell
Set-AppLockerPolicy -XmlPolicy "Chocolatey.xml" -Merge
```

Detection Script: (checks the active policy for presence of the 'Managed Installer')

```powershell
if (Get-AppLockerPolicy -Effective -Xml | Select-String -Pattern "Chocolatey" -Quiet) {
Write-Host "yay"
exit 0
}
Write-Host "nay"
exit 1
```

## References

https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/configure-authorized-apps-deployed-with-a-managed-installer  
https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/use-the-applocker-windows-powershell-cmdlets  
https://www.appcontrol.ai/post/wdac-managed-installers-the-game-changer-for-application-control  
