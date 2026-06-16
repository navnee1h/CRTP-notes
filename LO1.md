# LO1 — Domain Enumeration (Users, Computers, Admins)

**Category:** Enumeration
**Tools:** PowerView, ADModule, PowerHuntShares
**Domain:** `dollarcorp.moneycorp.local`

---

## 🎯 Objective

Enumerate the following for the `dollarcorp.moneycorp.local` domain:
- All users
- All computers
- Domain Administrators
- Enterprise Administrators

---

## ⚙️ Setup

```powershell
cd C:\AD\Tools\
C:\AD\Tools\InviShell\RunWithRegistryNonAdmin.bat
. C:\AD\Tools\PowerView.ps1
```

---

## 📋 Steps

### 1. Enumerate Domain Users

```powershell
Get-DomainUser
Get-DomainUser | select -ExpandProperty samaccountname
```

### 2. Enumerate Domain Computers

```powershell
Get-DomainComputer | select -ExpandProperty dnshostname
```

**Output (key machines):**
```
dcorp-dc.dollarcorp.moneycorp.local
dcorp-adminsrv.dollarcorp.moneycorp.local
dcorp-appsrv.dollarcorp.moneycorp.local
dcorp-ci.dollarcorp.moneycorp.local
dcorp-mgmt.dollarcorp.moneycorp.local
dcorp-mssql.dollarcorp.moneycorp.local
dcorp-sql1.dollarcorp.moneycorp.local
```

### 3. Enumerate Domain Admins Group

```powershell
Get-DomainGroup -Identity "Domain Admins"
Get-DomainGroupMember -Identity "Domain Admins"
```

**Members found:**
| Member | SID |
|--------|-----|
| `svcadmin` | `S-1-5-21-719815819-3726368948-3917688648-1118` |
| `Administrator` | `S-1-5-21-719815819-3726368948-3917688648-500` |

### 4. Enumerate Enterprise Admins (Parent Domain)

```powershell
Get-DomainGroupMember -Identity "Enterprise Admins" -Domain moneycorp.local
```

**Result:** `Administrator` @ `moneycorp.local`
**SID:** `S-1-5-21-335606122-960912869-3279953914-500`

---

## 🔧 Bonus — SMB Share Discovery (PowerHuntShares)

```powershell
Import-Module C:\AD\Tools\PowerHuntShares.psm1

# Create server list (excluding DC)
# Saved at: C:\AD\Tools\servers.txt

Invoke-HuntSMBShares -NoPing -OutputDirectory C:\AD\Tools\ -HostList C:\AD\Tools\servers.txt
```

**Key shares found:**
- `studentshare2` on one host
- `AI` share on another host

> Copy the HTML report to your host machine via the shared folder for analysis.

---

## 📌 Key Findings

| Item | Value |
|------|-------|
| Domain Admins | `svcadmin`, `Administrator` |
| Enterprise Admin SID | `S-1-5-21-335606122-960912869-3279953914-500` |
| Notable Machine | `dcorp-adminsrv` — has constrained delegation configured |