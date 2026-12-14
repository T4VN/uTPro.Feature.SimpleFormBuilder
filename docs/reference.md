> **Rendered documentation:** [docs.utpro.dev](https://docs.utpro.dev/uTPro.Feature.SimpleFormBuilder/) is the canonical, always-current home of this page.

# Reference

[← Back to README](../README.md)

## Static Assets

The package serves its `wwwroot` at the site root (`StaticWebAssetBasePath = /`), so:

- Backoffice assets resolve at `/App_Plugins/utpro-simple-form-builder/...` (where Umbraco discovers the package manifest)
- Front-end assets resolve at `/uTPro/simple-form/...`

## Configuration

All settings are optional - the package ships with safe defaults. Options live under `uTPro:Feature:Form` in `appsettings.json`:

| Section | Key | Default | Purpose |
|---|---|---|---|
| `uTPro:Feature:Form:RateLimit` | `Enabled` | `true` | Per-IP + per-form throttling of the public submit endpoint (`v2.3.0+`) |
| `uTPro:Feature:Form:RateLimit` | `PermitLimit` | `5` | Max submissions per window per IP + form |
| `uTPro:Feature:Form:RateLimit` | `WindowSeconds` | `60` | Fixed-window length in seconds |
| `uTPro:Feature:Form` | `FileUploadsPath` | `""` (`umbraco/Data/uTProSimpleFormUploads`) | Folder for uploaded files outside `wwwroot` (absolute, or relative to content root) |
| `uTPro:Feature:Form` | `MaxExportEntries` | `10000` | Maximum number of entries materialised in a single CSV/ZIP export (`<= 0` falls back to default) |

### Email notifications

When a form sets **Email To** (comma- or semicolon-separated addresses) and **Email Subject**, successful submissions send an HTML summary email via Umbraco's configured `IEmailSender` (SMTP). Sensitive/password fields are masked as `*****`, file fields show their filename only, and if SMTP is not configured on the host the notification is logged and skipped without failing the submission.

See [Security & Permissions -> Rate limiting](security.md#rate-limiting--anti-spam-v230) for details and reverse-proxy notes.

## Uploaded files storage (`v2.1.0+`)

Files submitted through `file` fields are **not** part of `wwwroot`. They are written to
the app content root under:

```
umbraco/Data/uTProSimpleFormUploads/{formAlias}/{yyyyMM}/{guid}{ext}
```

The root folder is configurable via `uTPro:Feature:Form:FileUploadsPath` (`v2.3.1+`) — absolute,
or relative to the content root — so multi-app deployments can share one folder. See
[Security & Permissions](security.md#storage-location-v231) for details.

This folder is never served statically. Files are only retrievable via the authenticated
`entry-file` endpoint (or bundled by the ZIP export), and are cleaned up when their entry
or form is deleted. See [Security & Permissions](security.md) for the full model.

## Database Tables

Created automatically on first startup.

**`uTProSimpleForm`** — form definitions

| Column | Type | Purpose |
|---|---|---|
| Id | int (PK) | Auto-increment |
| Name | nvarchar(255) | Display name |
| Alias | nvarchar(255) | Unique identifier used in code |
| FieldsJson | ntext | Legacy storage (empty for new forms) |
| GroupsJson | ntext | Groups → Columns → Fields as JSON |
| SuccessMessage | nvarchar(1000) | Shown after a successful submission |
| RedirectUrl | nvarchar(500) | Optional redirect after submission |
| EmailTo | nvarchar(500) | Notification recipient |
| EmailSubject | nvarchar(500) | Notification subject |
| StoreEntries | bit | Whether to save submissions |
| IsEnabled | bit | Active or disabled |
| VisibleColumnsJson | ntext | Backoffice entry table config |
| EnableRenderApi | bit | Allow the public render API |
| EnableEntriesApi | bit | Allow the public entries API |
| ShowInPicker | bit | Whether the form appears in the Form Picker data type (default true) |
| FolderId | int | Optional parent folder ID |
| IsDeleted | bit | Soft-deleted (Recycle Bin) flag |
| DeletedUtc | datetime | Timestamp moved to Recycle Bin |
| DeletedBy | nvarchar(255) | User who moved item to Recycle Bin |
| CreatedUtc / UpdatedUtc | datetime | Timestamps |

**`uTProSimpleFormFolder`** — nested form folders

| Column | Type | Purpose |
|---|---|---|
| id | int (PK) | Auto-increment |
| Name | nvarchar(255) | Folder display name |
| ParentId | int | Optional parent folder ID |
| SortOrder | int | Display sort order |
| IsDeleted | bit | Soft-deleted (Recycle Bin) flag |
| DeletedUtc / DeletedBy | datetime / nvarchar | Recycle Bin metadata |
| CreatedUtc / UpdatedUtc | datetime | Timestamps |

**`uTProSimpleFormEntry`** - submissions

| Column | Type | Purpose |
|---|---|---|
| Id | int (PK) | Auto-increment |
| FormId | int | Links to `uTProSimpleForm` |
| DataJson | ntext | Submitted data (sensitive fields encrypted; file fields store a `utpro-file:` reference, not the bytes) |
| IpAddress | nvarchar(100) | Submitter's IP |
| UserAgent | nvarchar(500) | Submitter's browser |
| CreatedUtc | datetime | Submission timestamp |

**`uTProSimpleFormSecurity`** - granular Group Security and User Security records

| Column | Type | Purpose |
|---|---|---|
| id | int (PK) | Auto-increment |
| PrincipalType | nvarchar | `group` or `user` |
| PrincipalKey | nvarchar | User group alias or user GUID key |
| PrincipalName | nvarchar | Cached display name of the principal |
| CanManageForms | bit | Create, edit, and delete forms |
| CanViewEntries | bit | View and export submitted entries |
| CanDeleteEntries | bit | Delete submitted entries |
| CanViewSensitive | bit | View decrypted sensitive entry values and sensitive uploads |
| CanAdministerSecurity | bit | Manage Group Security and User Security records |
| StartFormsJson | ntext | Optional JSON array of start-form IDs |
| FormAccessJson | ntext | Optional JSON map of explicit per-form access rules |
| CreatedUtc / UpdatedUtc | datetime | Timestamps |

## Migration Note

Migrations run automatically on startup via Umbraco's migration system (`AsyncMigrationBase`, compatible with Umbraco 17-18). The plan has five steps:

1. `utprosimpleform-init` - creates the `uTProSimpleForm` / `uTProSimpleFormEntry` tables and seeds the sample **Contact Us** form.
2. `utprosimpleform-showinpicker` - ensures the `ShowInPicker` column exists (idempotent; only does work on databases created before that column).
3. `utprosimpleform-securityroles` - legacy security-role migration step (retained as a no-op for upgrade continuity; superseded by `utprosimpleform-security`).
4. `utprosimpleform-security` - creates the `uTProSimpleFormSecurity` table for Group Security and User Security records.
5. `utprosimpleform-folders-trash` - creates `uTProSimpleFormFolder` and adds `FolderId`, `IsDeleted`, `DeletedUtc`, `DeletedBy` to `uTProSimpleForm`.

On startup the package also ensures a **uTPro Form Picker** data type exists (created once if missing).

To re-run migrations on a fresh database, delete the row keyed `Umbraco.Core.Upgrader.State+uTPro.uTProSimpleForm` from the `umbracoKeyValue` table (the migration plan is named `uTPro.uTProSimpleForm`).
