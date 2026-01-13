# Upgrade Call Record Insights

This page provides instructions for upgrading Call Record Insights to the latest version from previous releases.

> [!IMPORTANT]
> If you have created your own fork you will need to sync your fork with main first.

## Determine Your Current Version

Before upgrading, identify your current version:

1. Navigate to your function app in Azure Portal
2. Select **Configuration** on the left rail
3. Select **General settings** tab
4. Note the **.NET version** value:
   - If `.NET version` shows `6`, check `FUNCTIONS_WORKER_RUNTIME` in **Application settings** tab:
     - If `dotnet-isolated`: You're on **v1.3.0**
     - If `dotnet`: You're on **v1.1.x or v1.2.0**
   - If `.NET version` shows `10`: You're on **v2.0.0**

## Version History

| Version | .NET Version | Worker Model | Major Changes |
|---------|--------------|--------------|---------------|
| v2.0.0 | .NET 10 | Isolated | Framework upgrade to .NET 10 LTS |
| v1.3.0 | .NET 6 | Isolated | Tests, isolated worker model |
| v1.2.0 | .NET 6 | In-Process | Added organizer, caller, callee properties (Kusto schema change) |
| v1.1.0 | .NET 6 | In-Process | Initial public release |

## Choose Your Upgrade Path

**Recommended:** Staged upgrade (v1.x → v1.3.0 → v2.0.0)

- **From v1.1.x to v1.3.0**: Follow [Path A](#path-a-upgrade-from-v11x-to-v130)
- **From v1.2.0 to v1.3.0**: Follow [Path B](#path-b-upgrade-from-v120-to-v130)
- **From v1.3.0 to v2.0.0**: Follow [Path C](#path-c-upgrade-from-v130-to-v200)

---

## Path A: Upgrade from v1.1.x to v1.3.0

Includes Kusto schema changes and isolated worker migration. **Stays on .NET 6**.

### Step 1: Update Kusto Schema

Follow the [Upgrade Kusto Schema](Upgrade-Kusto-Schema) page to add the 15 new columns for v1.2.0.

> [!WARNING]
> Back up your CallRecords table before making changes

### Step 2: Update Worker Runtime Configuration

1. Navigate to your function app in Azure Portal
2. Select **Settings** on the left rail
3. Select **Environment Variables**
4. Select **App settings** tab
5. Locate the setting `FUNCTIONS_WORKER_RUNTIME`
6. Select **Edit** (pencil icon)
7. Change the value from `dotnet` to `dotnet-isolated`

![](media/ConfigAppSettings.png)

8. Select **Apply**
9. Select **Apply** again at the bottom
10. Select **Confirm** when prompted to restart

> [!NOTE]
> .NET version stays at `6` for v1.3.0. Do not change it.

### Step 3: Deploy Code Update

1. Select **Deployment Center** on the left rail

![](media/UpdateImage0.png)

2. Select **Sync** on the top menu

![](media/UpdateImage1.png)

3. Accept the redeploy dialog by selecting **Ok**

![](media/UpdateImage2.png)

4. Wait for the deployment to complete (typically 2-5 minutes)

### Step 4: Validate Deployment

1. Select **Logs** on the top menu to view deployment progress

![](media/UpdateImage3.png)

2. Verify the deployment completed successfully (status shows "Success (Active)")

3. Navigate to the health endpoint:
   ```
   https://<your-function-app-name>.azurewebsites.net/api/health
   ```

4. Confirm health response shows `"Healthy": true`

---

## Path B: Upgrade from v1.2.0 to v1.3.0

Isolated worker migration only. **Stays on .NET 6**. No Kusto schema changes.

### Step 1: Update Worker Runtime Configuration

1. Navigate to your function app in Azure Portal
2. Select **Settings** on the left rail
3. Select **Environment Variables**
4. Select **App settings** tab
5. Locate the setting `FUNCTIONS_WORKER_RUNTIME`
6. Select **Edit** (pencil icon)
7. Change the value from `dotnet` to `dotnet-isolated`

![](media/ConfigAppSettings.png)

8. Select **Apply**
9. Select **Apply** again at the bottom
10. Select **Confirm** when prompted to restart

> [!NOTE]
> .NET version stays at `6` for v1.3.0. Do not change it.

### Step 2: Deploy Code Update

1. Select **Deployment Center** on the left rail

![](media/UpdateImage0.png)

2. Select **Sync** on the top menu

![](media/UpdateImage1.png)

3. Accept the redeploy dialog by selecting **Ok**

![](media/UpdateImage2.png)

4. Wait for the deployment to complete (typically 2-5 minutes)

### Step 3: Validate Deployment

1. Select **Logs** on the top menu to view deployment progress

![](media/UpdateImage3.png)

2. Verify the deployment completed successfully (status shows "Success (Active)")

3. Navigate to the health endpoint:
   ```
   https://<your-function-app-name>.azurewebsites.net/api/health
   ```

4. Confirm health response shows `"Healthy": true`

---

## Path C: Upgrade from v1.3.0 to v2.0.0

Framework upgrade only. **No configuration changes required** - worker runtime already set in v1.3.0.

### Step 1: Update .NET Runtime Version

> [!NOTE]
> .NET 10 runtime version must be set using Azure CLI or PowerShell. It cannot be changed via the Azure Portal.

Using **Azure CLI**:
```bash
az functionapp config set --name <function-app-name> \
  --resource-group <resource-group-name> \
  --net-framework-version v10.0
```

Or using **Azure PowerShell**:
```powershell
Set-AzWebApp -Name <function-app-name> `
  -ResourceGroupName <resource-group-name> `
  -NetFrameworkVersion v10.0
```

The function app will automatically restart after this change.

> [!NOTE]
> Do NOT change `FUNCTIONS_WORKER_RUNTIME` - it should already be `dotnet-isolated` from v1.3.0.

### Step 2: Deploy Code Update

1. Select **Deployment Center** on the left rail

![](media/UpdateImage0.png)

2. Select **Sync** on the top menu

![](media/UpdateImage1.png)

3. Accept the redeploy dialog by selecting **Ok**

![](media/UpdateImage2.png)

4. Wait for the deployment to complete (typically 2-5 minutes)

### Step 3: Validate Deployment

1. Select **Logs** on the top menu to view deployment progress

![](media/UpdateImage3.png)

2. Verify the deployment completed successfully (status shows "Success (Active)")

3. Navigate to the health endpoint:
   ```
   https://<your-function-app-name>.azurewebsites.net/api/health
   ```

4. Confirm health response shows `"Healthy": true`

---

## What's New

### Version 1.3.0

- **Tests**: 73 automated tests covering core functionality
- **Isolated Worker Model**: Migrated from in-process to isolated worker model
- **Worker Runtime**: `dotnet-isolated` (changed from `dotnet`)
- **.NET Version**: 6.0 (unchanged from v1.2.0)
- **No Breaking Changes**: Backward compatible with existing data

### Version 2.0.0

- **Framework Upgrade**: .NET 6 → .NET 10 LTS (supported until November 2028)
- **Security Fixes**: Microsoft.Identity.Web 3.5.0 → 4.3.0 (fixes [GHSA-rpq8-q44m-2rpg](https://github.com/advisories/GHSA-rpq8-q44m-2rpg))
- **Package Updates**: Microsoft.Graph, Azure Functions Worker SDK, and all dependencies updated
- **Performance**: ~10-20% faster JSON processing
- **No Breaking Changes**: Configuration already set in v1.3.0

## Support Timeline

| Version | .NET Version | Support Until | Status |
|---------|--------------|---------------|--------|
| v2.0.0 | .NET 10 LTS | November 2028 | ✅ **Recommended** |
| v1.3.0 | .NET 6 | November 2024 | ⚠️ **EOL** |
| v1.2.0 | .NET 6 | November 2024 | ⚠️ **EOL** |
| v1.1.0 | .NET 6 | November 2024 | ⚠️ **EOL** |

> [!WARNING]
> .NET 6 reached end-of-life in November 2024. Upgrade to v2.0.0 is strongly recommended.
