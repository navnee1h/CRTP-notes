# LO3 — OU & GPO Enumeration

**Category:** Enumeration
**Tools:** PowerView
**Domain:** `dollarcorp.moneycorp.local`

---

## 🎯 Objective

- List all Organizational Units (OUs)
- List all computers in the **DevOps OU**
- List all Group Policy Objects (GPOs)
- Enumerate GPO applied on the **DevOps OU**

---

## ⚙️ Setup

```powershell
cd C:\AD\Tools\
C:\AD\Tools\InviShell\RunWithRegistryNonAdmin.bat
. C:\AD\Tools\PowerView.ps1
```

---

## 📋 Steps

### 1. List All OUs

```powershell
Get-DomainOU
Get-DomainOU | select -ExpandProperty name
```

### 2. List Computers in DevOps OU

```powershell
(Get-DomainOU -Identity "DevOps").distinguishedname | %{Get-DomainComputer -SearchBase $_}
```

### 3. List All GPOs in the Domain

```powershell
Get-DomainGPO
Get-DomainGPO | select displayname, name
```

**GPOs found:**

| Display Name | GUID |
|---|---|
| Default Domain Policy | `{31B2F340-016D-11D2-945F-00C04FB984F9}` |
| Students | `{7478F170-6A0C-490C-B355-9E4618BC785D}` |
| DevOps Policy | `{0BF8D01C-1F62-4BDC-958C-57140B67D147}` |

### 4. Get GPO Applied on DevOps OU

```powershell
# Step 1: Get the gplink attribute from the OU
(Get-DomainOU -Identity DevOps).gplink
```

**Output:**
```
[LDAP://cn={0BF8D01C-1F62-4BDC-958C-57140B67D147},cn=policies,cn=system,...;0]
```

```powershell
# Step 2: Query the specific GPO by its GUID
Get-DomainGPO -Identity '{0BF8D01C-1F62-4BDC-958C-57140B67D147}'
```

> Copy the GUID from the gplink output (no square brackets, no semicolon) and use it in the above command.

**Result:** GPO applied to DevOps OU = **`DevOps Policy`**

### 5. Bonus — GPO on StudentMachines OU

```powershell
(Get-DomainOU -Identity StudentMachines).gplink
Get-DomainGPO -Identity '{7478F170-6A0C-490C-B355-9E4618BC785D}'
```

**Result:** GPO on StudentMachines OU = **`Students`**

---

## 📌 Key Findings

| OU | Applied GPO |
|----|------------|
| `DevOps` | `DevOps Policy` (`{0BF8D01C-...}`) |
| `StudentMachines` | `Students` (`{7478F170-...}`) |
