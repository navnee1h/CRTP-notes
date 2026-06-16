# LO2 — ACL Enumeration

**Category:** Enumeration
**Tools:** PowerView
**Domain:** `dollarcorp.moneycorp.local`

---

## 🎯 Objective

- Enumerate ACLs for the Domain Admins group
- Find ACL entries where `student201` has interesting/abusable permissions

---

## ⚙️ Setup

```powershell
cd C:\AD\Tools\
C:\AD\Tools\InviShell\RunWithRegistryNonAdmin.bat
. C:\AD\Tools\PowerView.ps1
```

---

## 📋 Steps

### 1. Enumerate ACLs for Domain Admins Group

```powershell
Get-DomainObjectAcl -Identity "Domain Admins" -ResolveGUIDs
```

> This returns all ACE entries on the Domain Admins group object. Look for non-default entries with write/modify rights.

---

### 2. Find Interesting Permissions for student201

```powershell
Find-InterestingDomainAcl -ResolveGUIDs | ?{$_.IdentityReferenceName -match "student201"}
```

---

### 3. Check Permissions for RDPUsers Group

```powershell
Find-InterestingDomainAcl -ResolveGUIDs | ?{$_.IdentityReferenceName -match "RDPUsers"}
```

**Key Finding:**
```
ObjectDN              : CN=Control201User,CN=Users,DC=dollarcorp,...
ActiveDirectoryRights : GenericAll
IdentityReferenceName : RDPUsers
```

> `RDPUsers` group has **GenericAll** rights over `Control201User` through `Control204User`.
> Since `student201` is a member of `RDPUsers`, this is an **abusable privilege chain**.

---

## 📌 Key Findings

| Principal | Target Object | Rights | Abuse Path |
|-----------|---------------|--------|------------|
| `RDPUsers` (student201) | `Control201User`–`Control204User` | `GenericAll` | Full object control → password reset, shadow credentials, etc. |

> **Answer:** ActiveDirectory Rights for RDPUsers on ControlxUser = **`GenericAll`**
