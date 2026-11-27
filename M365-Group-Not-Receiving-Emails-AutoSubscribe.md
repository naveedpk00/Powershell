# M365 Group members not receiving group emails in their inbox

Fix for a Microsoft 365 Group (dynamic membership) where emails sent to the group reached the group mailbox but most members never saw them in their personal inbox.

## Issue

- An "All Staff" Microsoft 365 Group with **dynamic membership** (Entra ID rule) was used for company-wide communications from management and HR.
- Emails were delivered to the **group mailbox** successfully. This was not a mail flow problem.
- Only members who regularly opened the group in Outlook saw new messages. Non-office staff, mostly on mobile, missed them.
- Asking users to enable **Follow in Inbox** gave inconsistent results across New and Classic Outlook, because it depended on each user changing the setting themselves.

## Root cause

A Microsoft 365 Group is **not** a distribution list. Members only receive a copy of group conversations in their personal inbox if they are **subscribers** of the group.

On the affected group:

- `AutoSubscribeNewMembers` was **False**, so members added by the dynamic rule were never subscribed.
- 71 of 112 members (about 63%) were not subscribed, including the group owner and regular senders.
- The dynamic membership rule also included **service accounts** (for example an OCR processing mailbox), which should not receive all-staff mail.

## Fix

1. Connect to Exchange Online.
2. Export members who are not subscribers (`Get-GroupSubscriptionGap.ps1`).

 ```powershell
   # Check the current state before changing anything
   $g = "AllStaff@xyz.com"
   Get-UnifiedGroup $g | fl DisplayName,AutoSubscribeNewMembers,SubscriptionEnabled,HiddenFromExchangeClientsEnabled,AccessType,RequireSenderAuthenticationEnabled,EmailAddresses

   $members = Get-UnifiedGroupLinks $g -LinkType Members -ResultSize Unlimited
   $subs    = Get-UnifiedGroupLinks $g -LinkType Subscribers -ResultSize Unlimited
   "Members: $($members.Count)  Subscribers: $($subs.Count)"
   $members | Where-Object { $_.PrimarySmtpAddress -notin $subs.PrimarySmtpAddress } |
     Select DisplayName,PrimarySmtpAddress | Export-Csv .\AllStaff_NotSubscribed.csv -NoTypeInformation
```

3. Enable auto-subscribe for future members and Subscribe existing members, **excluding service and non-person accounts** (`Set-GroupSubscriptions.ps1`):

  ```
$g = "AllStaff@DDCDolphin.onmicrosoft.com"
$exclude = "SAP.OCR@xyz.com","Tr@xyz.com","Business.systems@xyz.com"

$toAdd = Import-Csv .\AllStaff_NotSubscribed.csv |
  Where-Object { $_.PrimarySmtpAddress -notin $exclude } |
  Select-Object -ExpandProperty PrimarySmtpAddress   # 68 users

Set-UnifiedGroup $g -AutoSubscribeNewMembers:$true
Add-UnifiedGroupLinks $g -LinkType Subscribers -Links $toAdd

```

4. Re-run the gap report. Only the excluded accounts should remain unsubscribed.

## Verification

- `Get-UnifiedGroup $Group | fl AutoSubscribeNewMembers` returns `True`.
- The subscriber count equals the member count minus the excluded accounts.
- Send a test email to the group and confirm it arrives in the inbox of previously affected users. Check the Focused Inbox **Other** tab too.
- Confirm the **next new starter** added by the dynamic rule appears as a subscriber.

## Notes and gotchas

- `AutoSubscribeNewMembers` only applies to members added **after** it is enabled. Existing members must be subscribed separately.
- For dynamic groups, Entra membership changes can take up to about 2 hours to appear in the group. Verify auto-subscribe with a real joiner.
- Users can still choose **Stop following** in Outlook. If delivery must be guaranteed, run the gap/fix script on a schedule (for example, an Azure Automation runbook).
- If staff must *always* receive mail with no opt-out, an **Exchange Dynamic Distribution Group** is the better object for broadcast-only mail.
- Review the dynamic membership rule so it excludes service, shared and system mailboxes.
- If `Install-Module` fails without admin rights, use `Install-Module ExchangeOnlineManagement -Scope CurrentUser`.

## Requirements

- ExchangeOnlineManagement PowerShell module
- Exchange Administrator (or equivalent) role

## References

- [Manage a group in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/create-groups/manage-groups)
- [Microsoft 365 Groups tasks (troubleshooting)](https://learn.microsoft.com/en-us/troubleshoot/exchange/groups-and-distribution-lists/o365-group-tasks)
- [Set-UnifiedGroup](https://learn.microsoft.com/en-us/powershell/module/exchange/set-unifiedgroup)
- [Add-UnifiedGroupLinks](https://learn.microsoft.com/en-us/powershell/module/exchange/add-unifiedgrouplinks)
