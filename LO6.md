# LO6 — GPO Abuse (Add to Local Admins)

**Category:** GPO Abuse / Lateral Movement
**Tools:** PowerView, gpmc.msc
**Target:** `dcorp-ci` (via `Applocker` GPO abuse)

---

## 🎯 Objective

Abuse an overly permissive Group Policy to add `student201` to the local Administrators group on `dcorp-ci`.

---

## 💡 Concept

`student201` (via RDPUsers group) has `GenericAll` rights on the **Applocker GPO** which is linked to the **Applocked OU** containing `dcorp-ci`. This means we can **edit the GPO** to add ourselves as local admin.

**Privilege chain:**
```
student201 → RDPUsers → GenericAll → Applocker GPO → Applocked OU → dcorp-ci
```

---

## 📋 Steps

### 1. Confirm student201's GPO Write Access

```powershell
C:\AD\Tools\InviShell\RunWithRegistryNonAdmin.bat
. C:\AD\Tools\PowerView.ps1

Get-DomainGPO | Get-DomainObjectAcl -ResolveGUIDs | ?{
    $_.ActiveDirectoryRights -match "CreateChild|WriteProperty|GenericAll" -and
    $_.SecurityIdentifier -match (Get-DomainUser student201).objectsid
}
```

### 2. Use PowerView to Enumerate GPO Permissions Directly

```powershell
Get-DomainGPOUserLocalGroupMapping -LocalGroup Administrators | ?{$_.ObjectName -match "student201"}
```

### 3. Edit the GPO via GPMC (GUI)

1. Open admin prompt → type `gpmc.msc`
2. Expand: `Forest → Domains → dollarcorp.moneycorp.local → Applocked`
3. Right-click **Applocker** policy → **Edit**
4. Navigate: `Policies → Windows Settings → Security Settings → Restricted Groups`
   - OR: `Computer Configuration → Preferences → Local Users and Groups`
5. Add `student201` to the local Administrators group
6. Force GP update on `dcorp-ci`:

```powershell
winrs -r:dcorp-ci cmd
gpupdate /force
```

### 4. Verify Admin Access

```powershell
winrs -r:dcorp-ci cmd
net localgroup Administrators
# → student201 should be listed
```

---

## 🔒 AppLocker Bypass (on dcorp-adminsrv)

For `dcorp-adminsrv` (also in Applocked OU), AppLocker blocks execution. Two bypass methods:

**Method A — Exploit Gap in AppLocker Rules:**
- Script rules allow `Everyone` to run scripts from `C:\Windows` and `C:\Program Files`
- Drop scripts/tools into `C:\Windows\Temp` or other allowed paths

**Method B — Disable AppLocker via GPO:**
1. Open `gpmc.msc`
2. Navigate to Applocker policy → Edit
3. Go to `Application Control Policies → AppLocker → Executable Rules`
4. Delete the restrictive rule for `Everyone`
5. Force GP refresh:
   ```powershell
   winrs -r:dcorp-adminsrv cmd
   gpupdate /force
   ```

---

## 📌 Key Findings

| Item | Value |
|------|-------|
| GPO Abused | `Applocker` policy on `Applocked` OU |
| Access path | `student201 → RDPUsers → GenericAll → GPO` |
| Machines affected | `dcorp-ci`, `dcorp-adminsrv` |
| Result | `student201` added to local Administrators on `dcorp-ci` |
