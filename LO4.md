# LO4 — Forest & Trust Enumeration

**Category:** Enumeration
**Tools:** PowerView, ADModule
**Domain:** `dollarcorp.moneycorp.local`

---

## 🎯 Objective

- Enumerate all domains in the `moneycorp.local` forest
- Map trusts of `dollarcorp.moneycorp.local`
- Identify external trusts in the `moneycorp.local` forest
- Check if trusts of a trusting forest can be enumerated

---

## ⚙️ Setup

```powershell
cd C:\AD\Tools\
C:\AD\Tools\InviShell\RunWithRegistryNonAdmin.bat
. C:\AD\Tools\PowerView.ps1
```

---

## 📋 Steps

### 1. Enumerate All Domains in the Forest (PowerView)

```powershell
Get-ForestDomain
Get-ForestDomain -Forest moneycorp.local
```

**Domains in moneycorp.local forest:**
- `moneycorp.local` (Forest Root)
- `dollarcorp.moneycorp.local`
- `us.dollarcorp.moneycorp.local`

### 2. Map Trusts of dollarcorp.moneycorp.local

```powershell
Get-DomainTrust
```

**Trust Map:**

| Source | Target | Type | Attributes | Direction |
|--------|--------|------|------------|-----------|
| `dollarcorp.moneycorp.local` | `moneycorp.local` | AD | `WITHIN_FOREST` | Bidirectional |
| `dollarcorp.moneycorp.local` | `us.dollarcorp.moneycorp.local` | AD | `WITHIN_FOREST` | Bidirectional |
| `dollarcorp.moneycorp.local` | `eurocorp.local` | AD | `FILTER_SIDS` | Bidirectional |

**Visual Forest Map:**
```
moneycorp.local (Forest Root)
│
├── dollarcorp.moneycorp.local  ◄── (our domain)
│       │
│       └── us.dollarcorp.moneycorp.local
│
└── [External Trust] ◄──FILTER_SIDS──► eurocorp.local
```

### 3. List Only External Trusts in moneycorp Forest

```powershell
Get-ForestDomain | %{Get-DomainTrust -Domain $_.Name} | ?{$_.TrustAttributes -eq "FILTER_SIDS"}
```

**Result:** `dollarcorp.moneycorp.local` ↔ `eurocorp.local` (External, Bidirectional)

### 4. List External Trusts of dollarcorp Only

```powershell
Get-DomainTrust | ?{$_.TrustAttributes -eq "FILTER_SIDS"}
```

---

## 🔧 ADModule Alternative

```powershell
C:\AD\Tools\InviShell\RunWithRegistryNonAdmin.bat
Import-Module C:\AD\Tools\ADModule-master\Microsoft.ActiveDirectory.Management.dll
Import-Module C:\AD\Tools\ADModule-master\ActiveDirectory\ActiveDirectory.psd1

# All domains in current forest
(Get-ADForest).Domains

# Map all trusts in current domain
Get-ADTrust -Filter *

# External trusts only
Get-ADTrust -Filter '(intraForest -ne $True) -and (ForestTransitive -ne $True)'

# Trust to eurocorp (querying the trusting forest)
Get-ADTrust -Filter * -Server eurocorp.local
```

---

## 📌 Key Findings

| Item | Value |
|------|-------|
| Forest Domains | `moneycorp.local`, `dollarcorp.moneycorp.local`, `us.dollarcorp.moneycorp.local` |
| External Trust | `dollarcorp.moneycorp.local` ↔ `eurocorp.local` |
| Trust Direction (eurocorp) | **BiDirectional** |
| SID Filtering on eurocorp trust | **Enabled** (`FILTER_SIDS`) — blocks cross-forest SID history attacks |

> **Note:** SID Filtering on the eurocorp trust means direct SID history abuse won't work. Use trust key or Kerberos ticket forgery instead (see LO20).