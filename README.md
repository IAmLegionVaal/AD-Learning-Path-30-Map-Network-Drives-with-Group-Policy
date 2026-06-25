# AD Learning Path 30 — Map Network Drives with Group Policy

## Objective
Deploy an SMB drive mapping with Group Policy Preferences and item-level targeting based on security-group membership.

## Prerequisites
- Reachable SMB share
- Resource access groups
- User OU
- Group Policy Management

## Setup
1. Create a user GPO linked to the Users OU.
2. Add a Drive Maps preference using **Update**.
3. Map `H:` to `\\SRV01\Helpdesk$` and label it `Helpdesk`.
4. Apply item-level targeting to `CORP\GG-IT-Support`.
5. Enable removal when the item no longer applies.
6. Test an authorized user, unauthorized user, group removal, offline behavior, and drive-letter conflicts.

## GPMC configuration
```text
User Configuration
  Preferences
    Windows Settings
      Drive Maps
        Action: Update
        Location: \\SRV01\Helpdesk$
        Drive letter: H:
        Label: Helpdesk
        Item-level targeting: CORP\GG-IT-Support
```

## Validation
```powershell
gpupdate.exe /force
gpresult.exe /scope user /r
Get-PSDrive -PSProvider FileSystem
Get-SmbMapping
Test-Path 'H:\'
Get-ItemProperty 'HKCU:\Network\H' -ErrorAction SilentlyContinue
```

## Evidence
Store the preference configuration, item-level targeting, mapped-drive output, authorized and unauthorized tests, group-removal behavior, offline result, troubleshooting, and final result under `evidence/`.

## Troubleshooting
- Drive-letter collision: select another letter or assess replacement behavior carefully.
- Mapping persists after group removal: enable remove-when-no-longer-applied and refresh the user's token.
- Access denied: a drive mapping does not override SMB or NTFS permissions.

## Security notes
Drive mappings are convenience, not authorization. Never store alternate credentials in preferences. Use DNS names rather than hardcoded IP addresses.

## Cleanup
Remove or disable the preference, refresh policy, and remove any stale test mapping with `Remove-SmbMapping` when required.

## References
- Microsoft Learn: Group Policy Preferences Drive Maps
- Microsoft Learn: Item-level targeting

## Next activity
`AD-Learning-Path-31-Deploy-Printers-with-Group-Policy`
