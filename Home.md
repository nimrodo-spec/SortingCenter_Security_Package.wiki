``Welcome to the SortingCenter_Security_Package wiki`

``⚠️ להריץ על DC עם PowerShell כ-Administrator``

``Import-Module ActiveDirectory``
``Import-Module GroupPolicy``

``# =============================``
``# Variables``
``# =============================``

``$DomainDN = (Get-ADDomain).DistinguishedName``
``$SortingCenters = @("SC01","SC02","SC03","SC04","SC05","SC06","SC07")``

``# =============================``
``# 1. Create Base OU Structure``
``# =============================``

``$BaseOUs = @(``
``"_Users",``
``"_Devices",``
``"_Servers",``
``"_Groups",``
``"_ServiceAccounts",``
``"SortingCenters"``
``)``

``foreach ($ou in $BaseOUs) {``
    ``if (-not (Get-ADOrganizationalUnit -Filter "Name -eq '$ou'" -ErrorAction SilentlyContinue)) {``
        ``New-ADOrganizationalUnit -Name $ou -Path $DomainDN -ProtectedFromAccidentalDeletion $true``
        ``Write-Host "Created OU: $ou"``
    ``}``
``}``

``# =============================``
``# 2. Create Sub-OUs``
``# =============================``

``# Users``
``New-ADOrganizationalUnit -Name "SharedSortingAccounts" -Path "OU=_Users,$DomainDN" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``
``New-ADOrganizationalUnit -Name "SharedCourierAccounts" -Path "OU=_Users,$DomainDN" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``
``New-ADOrganizationalUnit -Name "HQ" -Path "OU=_Users,$DomainDN" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``

``# Devices``
``New-ADOrganizationalUnit -Name "Kiosks" -Path "OU=_Devices,$DomainDN" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``
``New-ADOrganizationalUnit -Name "SortingTerminals" -Path "OU=_Devices,$DomainDN" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``
``New-ADOrganizationalUnit -Name "OfficePCs" -Path "OU=_Devices,$DomainDN" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``

``# Servers``
``New-ADOrganizationalUnit -Name "CoreDatacenter" -Path "OU=_Servers,$DomainDN" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``
``New-ADOrganizationalUnit -Name "SortingCentersServers" -Path "OU=_Servers,$DomainDN" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``

``# =============================``
``# 3. Create Sorting Centers OU Tree``
``# =============================``

``foreach ($sc in $SortingCenters) {``

    ``$SCPath = "OU=SortingCenters,$DomainDN"``

    ``if (-not (Get-ADOrganizationalUnit -Filter "Name -eq '$sc'" -SearchBase $SCPath -ErrorAction SilentlyContinue)) {``
        ``New-ADOrganizationalUnit -Name $sc -Path $SCPath -ProtectedFromAccidentalDeletion $true``
        ``Write-Host "Created Sorting Center OU: $sc"``
    ``}``

    ``New-ADOrganizationalUnit -Name "Users" -Path "OU=$sc,$SCPath" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``
    ``New-ADOrganizationalUnit -Name "Computers" -Path "OU=$sc,$SCPath" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``
    ``New-ADOrganizationalUnit -Name "Servers" -Path "OU=$sc,$SCPath" -ProtectedFromAccidentalDeletion $true -ErrorAction SilentlyContinue``
``}``

``# =============================``
``# 4. Create Shared Generic Accounts (Example)``
``# =============================``

``$SharedOU = "OU=SharedSortingAccounts,OU=_Users,$DomainDN"``

``for ($i=1; $i -le 10; $i++) {``

    ``$Username = "sc-shared-$i"``
    ``$Password = ConvertTo-SecureString "TempP@ss123!" -AsPlainText -Force``

    ``if (-not (Get-ADUser -Filter "SamAccountName -eq '$Username'" -ErrorAction SilentlyContinue)) {``
        ``New-ADUser ```
            ``-Name $Username ```
            ``-SamAccountName $Username ```
            ``-AccountPassword $Password ```
            ``-Enabled $true ```
            ``-Path $SharedOU ```
            ``-PasswordNeverExpires $false ```
            ``-ChangePasswordAtLogon $false``

        ``Write-Host "Created shared account: $Username"``
    ``}``
``}``

``# =============================``
``# 5. Create Security Groups``
``# =============================``

``$GroupsOU = "OU=_Groups,$DomainDN"``

``$SecurityGroups = @(``
``"GG-SharedSorting-Users",``
``"GG-Kiosk-Devices",``
``"GG-SortingCenter-Servers",``
``"GG-IT-Admins"``
``)``

``foreach ($group in $SecurityGroups) {``
    ``if (-not (Get-ADGroup -Filter "Name -eq '$group'" -ErrorAction SilentlyContinue)) {``
        ``New-ADGroup -Name $group -GroupScope Global -GroupCategory Security -Path $GroupsOU``
        ``Write-Host "Created group: $group"``
    ``}``
``}``

``# =============================``
``# 6. Create GPOs``
``# =============================``

``$GPOs = @(``
``"GPO-DOM-SecurityBaseline",``
``"GPO-USR-SharedSorting-Restrictions",``
``"GPO-DEV-Kiosk-Lockdown",``
``"GPO-SRV-SortingCenter-Hardening"``
``)``

``foreach ($gpo in $GPOs) {``
    ``if (-not (Get-GPO -Name $gpo -ErrorAction SilentlyContinue)) {``
        ``New-GPO -Name $gpo``
        ``Write-Host "Created GPO: $gpo"``
    ``}``
``}``

``# =============================``
``# 7. Link GPOs``
``# =============================``

``New-GPLink -Name "GPO-USR-SharedSorting-Restrictions" ```
    ``-Target "OU=SharedSortingAccounts,OU=_Users,$DomainDN" ```
    ``-Enforced No -ErrorAction SilentlyContinue``

``New-GPLink -Name "GPO-DEV-Kiosk-Lockdown" ```
    ``-Target "OU=Kiosks,OU=_Devices,$DomainDN" ```
    ``-Enforced No -ErrorAction SilentlyContinue``

``New-GPLink -Name "GPO-SRV-SortingCenter-Hardening" ```
    ``-Target "OU=SortingCentersServers,OU=_Servers,$DomainDN" ```
    ``-Enforced No -ErrorAction SilentlyContinue``

``Write-Host "Deployment completed successfully!"``

``🔐 מה הסקריפט לא עושה בכוונה?``

``הוא לא מגדיר עדיין את ההגדרות הפנימיות של ה-GPO (AppLocker, Kiosk וכו’) — זה נעשה דרך:``

``GPMC GUI``

``או Import-GPO מגיבוי שהכנו מראש``

```

`חבילת סקריפטים מוכנה לפריסה במרכזי מיון`

``AD Hybrid``

``Windows 10/11 mix``

``מחשבי רצפת מיון Domain Joined``

``Generic Shared Logins``

``RODC בכל מרכז``

``⚠️ להריץ כ-Domain Admin / Enterprise Admin היכן שנדרש.``

``1️⃣ AppLocker Whitelist – Baldar / Priority / Zebra``
``📜 Configure-AppLocker.ps1``
``# Run as Domain Admin``
``Import-Module AppLocker``

``# Create default rules``
``$policy = New-AppLockerPolicy -DefaultRule -User Everyone``

``# Add Baldar rule``
``$policy.RuleCollections.ExecutableRules += New-AppLockerFileRule ```
    ``-Name "Allow Baldar" ```
    ``-User "Domain Users" ```
    ``-FilePath "C:\Program Files\Baldar\*" ```
    ``-RuleType Path ```
    ``-Action Allow``

``# Add Priority rule``
``$policy.RuleCollections.ExecutableRules += New-AppLockerFileRule ```
    ``-Name "Allow Priority" ```
    ``-User "Domain Users" ```
    ``-FilePath "C:\Program Files\Priority\*" ```
    ``-RuleType Path ```
    ``-Action Allow``

``# Add Zebra Tools``
``$policy.RuleCollections.ExecutableRules += New-AppLockerFileRule ```
    ``-Name "Allow Zebra" ```
    ``-User "Domain Users" ```
    ``-FilePath "C:\Program Files\Zebra\*" ```
    ``-RuleType Path ```
    ``-Action Allow``

``# Set to Enforced``
``Set-AppLockerPolicy -PolicyObject $policy -Merge``


``📌 לאחר מכן:``

``הפעלת השירות Application Identity``

``Set-Service AppIDSvc -StartupType Automatic``
``Start-Service AppIDSvc``

``2️⃣ Assigned Access (Kiosk Mode)``

``מיועד ל-Shared Generic Account (לדוגמה: SORTING01)``

``📜 Configure-Kiosk.ps1``
``$User = "SORTING01"``
``$AppPath = "C:\Program Files\Baldar\Baldar.exe"``

``$KioskXml = @"``
``<AssignedAccessConfiguration>``
  ``<Profiles>``
    ``<Profile Id="SortingProfile">``
      ``<AllAppsList>``
        ``<AllowedApps>``
          ``<App DesktopAppPath="$AppPath"/>``
        ``</AllowedApps>``
      ``</AllAppsList>``
    ``</Profile>``
  ``</Profiles>``
  ``<Configs>``
    ``<Config>``
      ``<Account>$User</Account>``
      ``<DefaultProfile Id="SortingProfile"/>``
    ``</Config>``
  ``</Configs>``
``</AssignedAccessConfiguration>``
``"@``

``$KioskXml | Out-File "C:\kiosk.xml"``
``Set-AssignedAccess -ConfigurationPath "C:\kiosk.xml"``

``3️⃣ RODC Automatic Installation Blueprint``

``מותאם ל-7 מרכזי מיון עם שרת מקומי בכל אתר.``

``📜 Install-RODC.ps1``
``Import-Module ADDSDeployment``

``Install-WindowsFeature AD-Domain-Services -IncludeManagementTools``

``Install-ADDSDomainController ```
``-ReadOnlyReplica ```
``-DomainName "yourdomain.local" ```
``-SiteName "SortingCenter1" ```
``-InstallDNS ```
``-NoGlobalCatalog:$false ```
``-Credential (Get-Credential) ```
``-Force``


``📌 לאחר ההתקנה:``

``הגדר Password Replication Policy רק לחשבונות מרכז המיון``

``חסום Domain Admins מ-PRP``

``4️⃣ Audit + Event Forwarding``
``📜 Configure-Audit.ps1``
``# Enable advanced auditing``
``auditpol /set /subcategory:"Logon" /success:enable /failure:enable``
``auditpol /set /subcategory:"Account Logon" /success:enable /failure:enable``
``auditpol /set /subcategory:"Process Creation" /success:enable``

``# Enable command line logging``
``reg add "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Audit" ```
``/v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f``

``# Enable WinRM``
``winrm quickconfig -q``

``# Start Event Forwarding``
``wecutil qc``


``📌 מומלץ:``

``מרכז לוגים ב-HQ DC``

``Dashboard ב-Event Viewer + Custom View``

``חיבור ל-SIEM אם קיים``

``5️⃣ Password Rotation for Shared Accounts``
``📜 Rotate-SharedPasswords.ps1``
``Import-Module ActiveDirectory``

``$Accounts = Get-ADUser -Filter {Name -like "SORTING*"} -SearchBase "OU=Shared,DC=yourdomain,DC=local"``

``foreach ($Account in $Accounts) {``

    ``$NewPassword = [System.Web.Security.Membership]::GeneratePassword(14,3)``
    ``$SecurePass = ConvertTo-SecureString $NewPassword -AsPlainText -Force``

    ``Set-ADAccountPassword -Identity $Account -NewPassword $SecurePass -Reset``
    ``Set-ADUser -Identity $Account -ChangePasswordAtLogon $false``

    ``Write-Output "$($Account.SamAccountName) password rotated."``
``}``


``📌 מומלץ להריץ דרך:``

``Scheduled Task ב-DC``

``או Azure Automation (אם Hybrid)``

``6️⃣ GPO Export Package (Import Ready)``

``ב-HQ DC:``

``Backup-GPO -All -Path "C:\GPO-Backup"``


``להטמעה באתר חדש:``

``Import-GPO -BackupId <GUID> -Path "C:\GPO-Backup" -TargetName "SortingCenter-GPO"``

``🔐 אבטחה מומלצת בסביבה שלך``

``בהתאם למבנה של:``

``7 מרכזי מיון``

``1000 שליחים``

``Shared Logins``

``שרתים מקומיים``

``מומלץ להוסיף:``

``VLAN מבודד לרצפת מיון``

``RODC בלבד באתרים``

``חסימת USB דרך GPO``

``AppLocker Enforced``

``Automatic Logoff אחרי 10 דקות``

``Logon Banner עם זיהוי מצלמות``

```
``👉 Security + Monitoring Package`

``מה כלול ב-ZIP:``

``✅ Configure-AppLocker.ps1``

``✅ Configure-Kiosk.ps1``

``✅ Rotate-SharedPasswords.ps1``

``✅ Configure-Audit.ps1``

``✅ GenericLogin-Dashboard.ps1``


``👉 Enterprise Monitoring Package``

``מה כלול:``

``✅ Enterprise-GenericLogin-Dashboard.ps1``

``דוח HTML ניהולי``

``סיכום לפי חשבון Shared``

``סיכום לפי תחנה``

``פירוט התחברויות``

``טווח זמן: 24 שעות אחורה (ניתן לשינוי)``

``✅ README עם הוראות פריסה והמלצת Scheduled Task``



``מה כולל ה-SOC Package:``

``🛡 SOC-GenericLogin-Dashboard.ps1``

``סינון חשבונות SORTING*``

``זיהוי התחברויות מחוץ לשעות עבודה (06:00–20:00)``

``דוח HTML מפורט``

``ייצוא CSV לניתוח מתקדם``

``סיכום לפי חשבון Shared``

``סיכום חריגות After-Hours``

``🚨 SOC-EmailAlert.ps1``

``שולח התראת מייל אם זוהתה פעילות חריגה``

``ניתן לחבר ל-SOC / NOC / מנהל תפעול``

``מותאם להרצה כ-Scheduled Task``

``המלצת פריסה בארגון שלך (7 מרכזי מיון)``

``בהתחשב בכך שיש:``

``RODC בכל אתר``

``Shared Generic Logins``

``שרתים מקומיים``

``מומלץ:``

``להריץ Dashboard כל שעה ב-HQ DC``

``להפעיל Email Alert מיד לאחר מכן``

``לשמור CSV בשיתוף מרכזי``

``לחבר ל-SIEM (אם קיים)``
`***`
`>`
````