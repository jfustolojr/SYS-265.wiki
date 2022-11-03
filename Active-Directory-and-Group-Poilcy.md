## Configuring Active Directory With PowerShell
There are a number of modules available in PowerShell to manage AD services and configuration. The basic ones are:

Creating a new Organizational Unit (OU) called "Software Deploy":
```powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=JOSEPH,DC=LOCAL"
```
Moving a computer (WKS01-joseph) into the OU:
```powershell
Get-ADComputer "wks01-joseph" | Move-ADObject -TargetPath "OU=Software Deploy,DC=JOSEPH,DC=LOCAL"
```
Moving a user (joseph.fustolo) into the OU:
```powershell
Get-ADUser "joseph.fustolo" | Move-ADObject -TargetPath "OU=Software Deploy,DC=JOSEPH,DC=LOCAL"
```
Deleting an OU (TestOU) with accidental deletion prevention:
```powershell
Set-ADObject -Identity "OU=TestOU,DC=JOSEPH,DC=LOCAL" -ProtectedFromAccidentalDeletion:$false -PassThru | Remove-ADOrganizationalUnit -Confirm:$false
```
## Installing Software With Group Policy
It is possible to force clients of an AD server to install specific software with Group Policy. To accomplish this, there needs to be a network file share that Group Policy can point to. This can be done using the "File and Network Services" Role on Windows Server 2019.

1. Click on "File and Network Services" > "Shares"
2. Right-click an empty spot in the column and select "New Share"
3. Select the current server (or server that has the software installer) to install the share on
4. Follow default/preferred settings for the share.
5. Add the software installer to the new share.

Then, we can create the group policy.

1. Open Group Policy Management (install it if not already)
2. Navigate to the OU that the Group Policy will be created for
3. Right-Click and select "Create a GPO in this domain and Link it here..."
4. Name the GPO
5. Right-click the new GPO and select "Edit"
6. Navigate to Computer Configuration > Policies > Software Settings
7. Right-click "Software installation" and select Package
8. Find and add the software installer located in the file share.
9. Keep the installation method as Assigned.

With this finished, run a gpupdate /force on each workstation or wait until they shutdown/restart and the software will install. We can verify the installation was successful using Event Viewer. This can also be checked using PowerShell:
```powershell
Get-EventLog -LogName System -Source "Application Management Group Policy"
```
