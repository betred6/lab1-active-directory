# Lab 1 — Active Directory Domain Services on Windows Server 2025

**🎬 Watch the walkthrough:** https://www.loom.com/share/d870e28efbcd4ababaa6a75f57892a1a

## Overview

I built a single-forest, single-domain Active Directory environment from scratch on Windows Server 2025 on Azure: I promoted a domain controller for `lab.local`, structured the directory with 5 organizational units (OUs), created 4 users and 4 security groups, and enforced settings with an IT Security Policy Group Policy Object (GPO). This is a hands-on lab, presented as a lab — it mirrors the identity work a system administrator or IT support technician does every day: creating accounts, controlling who can sign in, and pushing the same security rules to every machine.

## Business Problem

A company needs one central place to create accounts, control who can sign in, and push the same security rules to every computer. Without it, every PC is managed by hand, settings drift from machine to machine, and access is hard to remove when someone leaves. Active Directory solves that: one directory holds the users, groups, and policies, so an admin grants or revokes access in one place and the change applies everywhere.

## Skills Demonstrated

- Windows Server 2025 on Azure
- Active Directory Domain Services (AD DS) installation and domain controller promotion
- OU design and role-based security groups
- User provisioning and group membership
- Group Policy (GPMC) — password policy, screen lock, removable storage restrictions
- PowerShell administration (`New-ADOrganizationalUnit`, `New-ADGroup`, `New-ADUser`, `Add-ADGroupMember`)
- Verification with AD PowerShell cmdlets

## Key Lessons Learned

- **Most Active Directory problems are DNS problems.** If a machine cannot find the domain controller, check DNS first — the DC is also the DNS server for the domain.
- **Grant access through groups, never to individual users.** Removing a user from a group revokes access instantly and auditably; direct-to-user permissions do not scale.
- **Disable, don't delete, when someone leaves.** Disabling preserves the audit trail and avoids orphaning anything tied to the account.
- **Policy belongs on the OU, not on each machine.** Linking the GPO to the IT OU means everything placed in that OU gets the same rules automatically.
- **Installing the AD DS role does not create a domain.** Promotion is the step that creates the forest, the domain, and makes the server authoritative for sign-ins.

## Architecture

```mermaid
flowchart TB
    Forest["Forest: lab.local"] --> Domain["Domain: lab.local<br/>Windows Server 2025 on Azure<br/>Domain Controller + DNS"]
    Domain --> OU_IT["OU: IT"]
    Domain --> OU_Fin["OU: Finance"]
    Domain --> OU_HR["OU: HR"]
    Domain --> OU_Sales["OU: Sales"]
    Domain --> OU_Comp["OU: Computers"]
    OU_IT --> Grp_IT["Group: IT_Admins<br/>(Global · Security)"] --> U1["alice.chen"]
    OU_Fin --> Grp_Fin["Group: Finance_Users<br/>(Global · Security)"] --> U2["bob.patel"]
    OU_HR --> Grp_HR["Group: HR_Users<br/>(Global · Security)"] --> U3["carol.jones"]
    OU_Sales --> Grp_Sales["Group: Sales_Users<br/>(Global · Security)"] --> U4["david.smith"]
    GPO["GPO: IT Security Policy<br/>• Min password length: 12<br/>• Complexity: Enabled<br/>• Screen lock: 900s<br/>• Removable storage: Denied"] -.->|Linked to| OU_IT
```

## What I Built

| Item | Exact spec |
|---|---|
| Platform | Windows Server 2025 on Azure |
| Forest / domain | `lab.local` (single forest, single domain) |
| Organizational units (5) | IT, Finance, HR, Sales, Computers |
| Security groups (4, Global scope) | `IT_Admins`, `Finance_Users`, `HR_Users`, `Sales_Users` |
| Users (4) | `alice.chen` (IT), `bob.patel` (Finance), `carol.jones` (HR), `david.smith` (Sales) |
| Group Policy | `IT Security Policy`, linked to the IT OU |

The GPO settings:

| Policy | Setting | Value |
|---|---|---|
| Password Policy | Minimum password length | 12 |
| Password Policy | Password must meet complexity requirements | Enabled |
| Security Options | Interactive logon: Machine inactivity limit | 900 seconds (15-minute screen lock) |
| Removable Storage Access | All removable storage classes: Deny all access | Enabled |

## Steps

1. **Provisioned the Azure VM** running Windows Server 2025 and connected over RDP.
2. **Installed the AD DS role** and the Group Policy Management Console:

   ```powershell
   Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
   Install-WindowsFeature -Name GPMC
   ```

3. **Promoted the server to a domain controller**, creating a new forest with root domain `lab.local`, with DNS installed and a DSRM password set for disaster recovery. The server restarted to complete promotion.
4. **Created the 5 OUs** (IT, Finance, HR, Sales, Computers) under `DC=lab,DC=local`.
5. **Created the 4 Global security groups**, one in each department OU, then **created the 4 users** in their department OUs using a `firstname.lastname` naming convention and added each user to their department group. The password variable has to be defined before `New-ADUser` runs — running the block out of order makes PowerShell prompt for `Name:` and fail.
6. **Created and linked the `IT Security Policy` GPO** to the IT OU in Group Policy Management and configured the four settings in the table above.

## Verification

I verified the build with AD PowerShell cmdlets and the screenshots below:

| Check | Command | Expected result |
|---|---|---|
| Domain controller is running | `Get-ADDomainController` | Returns DC info including forest `lab.local` |
| OUs exist | `Get-ADOrganizationalUnit -Filter *` | Lists all 5 OUs created |
| Users exist and are enabled | `Get-ADUser -Filter {Enabled -eq $true}` | Lists the 4 test accounts |
| Group memberships correct | `Get-ADGroupMember -Identity IT_Admins` | Returns `alice.chen` |
| GPO is linked | `Get-GPInheritance -Target 'OU=IT,DC=lab,DC=local'` | Shows `IT Security Policy` as linked |

## Screenshots

![testVm overview](screenshots/testvm-overview.png)
![Domain controller verification](screenshots/domain-controller.png)
![Organizational units](screenshots/organizational-units.png)
![Users](screenshots/users.png)
![Security groups](screenshots/security-groups.png)
![IT_Admins membership](screenshots/it-admins-membership.png)
![GPO inheritance for the IT OU](screenshots/gpo-inheritance-it-ou.png)

## Decision Record

- **One forest, one domain (`lab.local`).** Most small-to-medium organizations run exactly this shape, so it is the right scope for learning the core tasks without multi-domain complexity.
- **Department OUs (IT / Finance / HR / Sales) plus a Computers OU.** OUs exist so different policy can apply to different departments from one place; separating computer objects keeps user policy and computer policy from mixing.
- **Access through Global security groups, one per department.** Role-based access at the identity layer: add a person to `Finance_Users` once instead of granting permissions account by account.
- **GPO linked to the IT OU, not the whole domain.** Scoping the stricter policy (12-character passwords, USB denial) to IT first shows how policy targets an OU instead of hitting everyone at once.
- **Azure VM instead of a local hypervisor.** No local hardware requirement, and it matches where this work increasingly lives — the same concepts carry into Microsoft Entra ID.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| User cannot sign in | Account disabled or locked, password expired, or PC cannot reach the DC | Check the account is enabled and not locked, check password expiry, confirm the PC can reach the domain controller |
| Policy not applying | User/computer not in the linked OU, or policy has not refreshed | Run `gpupdate /force`, then `gpresult /r` to see which GPOs applied and whether the object sits in the right OU |
| Domain join or trust errors | DNS not pointing at the domain controller | Check DNS first — most AD problems are DNS problems |
| PowerShell prompts for `Name:` when creating users | `New-ADUser` ran before `$password` was defined | Run the whole user-creation block together, `$password` first |
| Cannot copy and paste into the VM | RDP clipboard sharing off | RDP client → Show Options → Local Resources → check Clipboard, reconnect |
| Cannot RDP after promotion | Signing in as the local Administrator instead of the domain admin | Sign in as `LAB\Administrator` |
| AD Users and Computers not showing | RSAT tools not installed | Run `dsa.msc`, or `Add-WindowsFeature RSAT-ADDS` |

## Production Readiness / What I'd Do Differently

This is a single-DC lab, and production would need more around it:

- **A second domain controller** for redundancy — one DC is a single point of failure for every sign-in.
- **Tiered administration** (no domain admin logons on workstations), **LAPS** for local admin password rotation, and DC-level threat detection, because AD is a primary ransomware target.
- **No static lab passwords.** A shared placeholder password is fine for repeatable lab setup only; in a real environment that is a finding, not a practice. Pair account creation with `ChangePasswordAtLogon` or a secrets/password manager.
- **Restrict RDP** to my own IP instead of leaving 3389 reachable, and stop the VM between sessions for cost control.
- Next time I would also domain-join a client workstation and prove the GPO end to end on a real sign-in, not just at the inheritance level.

## Cleanup

Stop (deallocate) the Azure VM between sessions to pause compute billing; delete the resource group when the lab is fully done so nothing keeps costing money. Keep the screenshots and this README — they are the evidence of the build after the VM is gone.

---

**Author:** Betredawit Arega · **Lab environment:** Azure · Windows Server 2025 · PowerShell
