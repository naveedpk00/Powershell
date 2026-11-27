# Teams Phone Number to Active Directory Sync

PowerShell scripts that read Microsoft Teams phone number assignments and write them to the `telephoneNumber` attribute of the matching on-premises Active Directory users.

Use this when Teams is the source of truth for phone numbers, but AD, address books, or other systems still read `telephoneNumber` from AD.

## How it works 

```
Microsoft Teams (Get-CsOnlineUser)
        |  1. Connect to Teams (optionally as a delegated admin)
        |  2. Find users that have a LineURI
        |  3. Clean the data (strip domain and "tel:" prefix)
        v
Teams_User_Details.csv
        |  4. Import the CSV
        |  5. Match each row to an AD user by UserPrincipalName
        v
Active Directory (Set-ADUser -Replace telephoneNumber)
```

| Stage | Where it runs | Purpose |
|-------|---------------|---------|
| 1. Export | Any machine with the `MicrosoftTeams` module | Export Teams users and phone numbers to CSV |
| 2. Import | Domain-joined machine with the `ActiveDirectory` (RSAT) module | Write the numbers to AD |

## Prerequisites

- PowerShell 5.1 or PowerShell 7+
- [MicrosoftTeams module](https://www.powershellgallery.com/packages/MicrosoftTeams)
- Teams admin rights (or delegated/GDAP admin rights for a customer tenant)
- Stage 2 only: RSAT ActiveDirectory module and permission to edit `telephoneNumber`
- Write access to the output folder (examples use `C:\`)

## Stage 1: Export phone numbers from Teams

### Install or update the module

```powershell
Install-Module -Name MicrosoftTeams -Force
Update-Module  -Name MicrosoftTeams
```

### Connect

```powershell
$Domain = "yourdomain.com"

# Delegated (partner) admin access to a customer tenant
Connect-MicrosoftTeams -DelegatedOrganization $Domain

# Optional: only if you also need Exchange Online
Connect-ExchangeOnline -DelegatedOrganization $Domain
```

If you are an admin in your own tenant, run `Connect-MicrosoftTeams` with no parameters.

### Explore the data (optional)

```powershell
# Phone number assignments
Get-CsPhoneNumberAssignment | Select-Object UserId, TelephoneNumber
Get-CsPhoneNumberAssignment | Select-Object UserId, UserPrincipalName, AssignedPstnTargetId, TelephoneNumber

# A single user
Get-CsPhoneNumberAssignment -Identity "user@yourdomain.com"

# All users with their LineURI
Get-CsOnlineUser | Select-Object DisplayName, UserPrincipalName, LineURI
```

`LineURI` is the number as Teams stores it, for example `tel:+64xxxxxxxxxx` or `tel:+64xxxxxxxxxxx0;ext=1234`.

### Export to CSV

```powershell
Get-CsOnlineUser |
    Where-Object { $_.LineURI -ne $null -and $_.LineURI -ne "" } |
    Select-Object `
        @{Name = "UserPrincipalName"; Expression = { $_.UserPrincipalName -replace "@$Domain", "" }},
        @{Name = "LineURI";           Expression = { ($_.LineURI -replace "tel:", "") -replace "[^\d+]", "" }} |
    Export-Csv -Path "C:\Teams_User_Details.csv" -NoTypeInformation
```

| Part | What it does |
|------|--------------|
| `Where-Object { ... }` | Keeps only users with a phone number assigned |
| `-replace "@$Domain", ""` | Removes the domain, leaving the username |
| `-replace "tel:", ""` | Removes the `tel:` prefix |
| `-replace "[^\d+]", ""` | Removes everything except digits and `+` |
| `Export-Csv -NoTypeInformation` | Writes a clean CSV without the `#TYPE` header |

> **Note on extensions:** the last `-replace` removes `;ext=` but keeps the extension digits, so `+441234567890;ext=1234` becomes `+4412345678901234`. If you use extensions, strip them first with `-replace ";ext=.*$", ""`.

### Example output

```csv
"UserPrincipalName","LineURI"
"jsmith","+64xxxxxxxxxxxx"
"adoe","+64xxxxxxxxxxxxxxxx"
```

## Stage 2: Write the numbers to Active Directory

Run this on a domain-joined machine with the `ActiveDirectory` module.

```powershell
$Domain = "yourdomain.com"
$users  = Import-Csv -Path "C:\Teams_User_Details.csv"

foreach ($user in $users) {
    # Rebuild the full UPN
    $userPrincipalName = "$($user.UserPrincipalName)@$Domain"

    # Find the matching AD account
    $adUser = Get-ADUser -Filter { UserPrincipalName -eq $userPrincipalName } -Properties telephoneNumber

    if ($adUser) {
        Set-ADUser -Identity $adUser.DistinguishedName -Replace @{ telephoneNumber = $user.LineURI }
        Write-Host "Updated phone number for: $($user.UserPrincipalName) to $($user.LineURI)"
    }
    else {
        Write-Host "User not found in Active Directory: $($user.UserPrincipalName)"
    }
}
```

What it does:

- Matches each CSV row to an AD user by `UserPrincipalName`
- Replaces `telephoneNumber` with the number from Teams
- Reports any user it cannot find and continues

## Safety recommendations

1. **Dry run first.** Add `-WhatIf` to `Set-ADUser` to preview changes.
2. **Back up current values** before running:
   ```powershell
   Get-ADUser -Filter * -Properties telephoneNumber |
       Select-Object UserPrincipalName, telephoneNumber |
       Export-Csv "C:\AD_Phone_Backup.csv" -NoTypeInformation
   ```
3. **Review the CSV** before importing it.
4. **Test on one or two accounts** before running for everyone.
5. **Do not commit real data.** Add `*.csv` to `.gitignore` so exports with names and phone numbers never reach the repository.

## Troubleshooting

| Problem | Likely cause or fix |
|---------|---------------------|
| `-DelegatedOrganization` not accepted | Update the module with `Update-Module MicrosoftTeams`. Use a single dash, on the same line as the cmdlet. |
| CSV is empty | No users have a `LineURI`. Check with `Get-CsOnlineUser \| Select DisplayName, LineURI`. |
| "User not found in Active Directory" | The UPN in AD differs from the Teams UPN, or the account is not on-premises. |
| Access denied on `Set-ADUser` | Your account cannot edit `telephoneNumber` on the target OU. |
| Numbers look wrong | Check the cleanup regex, especially if you use extensions. |

## Suggested repository layout

```
.
├── README.md
├── Export-TeamsPhoneNumbers.ps1
├── Import-PhoneNumbersToAD.ps1
└── .gitignore
```

## Disclaimer

These scripts modify Active Directory. Test in a non-production environment and keep a backup before running them in production.
