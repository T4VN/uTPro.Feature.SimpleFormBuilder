> **Rendered documentation:** [docs.utpro.dev](https://docs.utpro.dev/uTPro.Feature.SimpleFormBuilder/) is the canonical, always-current home of this page.

# Security & Permissions

[← Back to README](../README.md)

## Overview

- **Sensitive fields** (password type or fields marked sensitive) are encrypted via ASP.NET Data Protection before storage and masked in the UI by default.
- **Form management** (create/edit/delete, delete entries) requires `canEdit` (admin or Settings access).
- **Sensitive data viewing** requires admin or the `sensitiveData` group.
- **Public APIs** are disabled by default per form and must be explicitly enabled.

## Roles, Permissions & Form Security

Two layers govern access to the backoffice UI and APIs:

1. **Section visibility** - a user sees the **uTPro Form** menu only if their user group is granted that section (independent of any other section).
2. **Form Security (`FormAccess`)** - resolved per user from the `uTProSimpleFormSecurity` table. Administrators always have full access. If a user has a custom **User Security** record, it takes precedence over all Group Security records; otherwise permissions are aggregated across the user's groups, with uncustomised groups falling back to built-in defaults (`ManageForms` / `DeleteEntries` for Settings-section access, `ViewEntries` for Settings or `uTPro Form` section access, and `ViewSensitive` for the `sensitiveData` group). The five permission flags are:
   - `canEdit` (`ManageForms`) - create, edit, import/export, and delete forms (default: Administrators or groups with Settings-section access).
   - `canViewEntries` (`ViewEntries`) - view entries, download non-sensitive uploaded files, and export CSV/ZIP.
   - `canDeleteEntries` (`DeleteEntries`) - delete individual or bulk entries.
   - `canViewSensitive` (`ViewSensitive`) - view decrypted sensitive/password values and download sensitive uploaded files (default: Administrators or `sensitiveData` group).
   - `canAdministerSecurity` (`AdministerSecurity`) - manage Group Security and User Security records (default: Administrators).

Security records also support **Start Forms** (restricting which forms a group or user can see) and **per-form access rules** (`FormAccess` map) for fine-grained overrides.

| Capability | Required permission |
|---|---|
| See the **uTPro Form** menu | Group granted the *uTPro Form* section |
| View form list, view entries, export data (CSV / ZIP), download non-sensitive uploads | `canViewEntries` |
| Create / edit / delete / import forms | `canEdit` |
| Delete entry / bulk delete | `canDeleteEntries` |
| See decrypted sensitive/password values (else `*****`) and download sensitive uploads | `canViewSensitive` |
| Configure Group Security and User Security | `canAdministerSecurity` |

### Form Security Management API

All security management endpoints live under `/umbraco/management/api/v1/utpro/simple-form` and require `canAdministerSecurity` (Administrators always have it):

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/user-groups` | List Umbraco user groups for the Group Security tree |
| `POST` | `/users` | List non-admin backoffice users eligible for a User Security record |
| `POST` | `/security-users` | List users that have a custom User Security record |
| `POST` | `/security-forms` | List all forms for the Form Security / Start Forms chooser |
| `POST` | `/security-get` | Get permissions, start forms, and per-form access rules for a group or user |
| `POST` | `/security-save` | Save Group Security or User Security settings |
| `POST` | `/security-delete` | Reset a group to built-in defaults or remove a User Security record |

> The backoffice API requires a valid backoffice login and enforces the resolved `FormAccess` flags on every action. The section grant controls UI visibility.

## How sensitive-data encryption works (encode / decode)

![Sensitive data masked / encrypted in entries](../Image/Screenshots/sensitive-data.png)

Encryption uses **ASP.NET Core Data Protection** (`IDataProtector`) — the same primitive Umbraco itself uses. Under the hood it is authenticated symmetric encryption (**AES-256-CBC + HMAC-SHA256**); the protector is created with a fixed *purpose* string (`uTPro.uTProSimpleForm.SensitiveField`).

**Encode (on submit)** — for each field whose **Type is `password`** or that has **Sensitive Data** enabled:

```
storedValue = "uTProEncode:" + Protector.Protect(rawValue)
```

The raw value is encrypted and a marker prefix (`uTProEncode:`) is prepended, then saved into the entry's `DataJson`. Non-sensitive fields are stored as-is.

**Decode (on read)** — when entries are loaded for the backoffice or the entries API, each value is checked for the `uTProEncode:` prefix:

- **Viewer may see sensitive data** (admin or `sensitiveData` group) → `Protector.Unprotect(...)` returns the original value.
- **Otherwise** → the value is replaced with `*****` (never decrypted, never sent to the client).
- If decryption fails (e.g. the key is gone) the value shows as `[decryption error]` rather than leaking ciphertext.

**Important operational notes:**

- **Encryption only applies to NEW submissions** made while the field is sensitive. Turning *Sensitive Data* on later does **not** retro-encrypt or mask values that were already stored as plain text (those have no `uTProEncode:` prefix).
- The encryption **keys are managed by ASP.NET Data Protection**, not by this package. They are persisted by the host. On **uTPro** hosts the ring lives in `umbraco/Data/ProtectionKeys` (configurable via `uTPro:DataProtection:KeysPath` — see the *Data Protection keys* section of the uTPro configuration docs). **Back them up and keep them stable** — if the key ring is lost or changes, previously encrypted values can no longer be decrypted. A ring placed under any TEMP-style folder *will* eventually be wiped by cleanup tooling, so never host it there.
- On a **load-balanced / multi-server** setup, configure a **shared Data Protection key ring** (file share, Azure Blob, Redis, …) so every server can decrypt.
- The marker prefix and *purpose* string are implementation details — changing them in a future version would make existing encrypted values unreadable.

## File uploads (`v2.1.0+`)

Files submitted through a `file` field are stored **outside `wwwroot`**, under
`umbraco/Data/uTProSimpleFormUploads/{formAlias}/{yyyyMM}/{guid}{ext}`, so they are
**never served as static content** and cannot be reached by guessing a URL.

- In the entry the value is a `utpro-file:{fileName}|{token}` reference. `{token}` is the
  relative storage path encrypted with `IDataProtector` (purpose `uTPro.uTProSimpleForm.FileToken`),
  so the physical location is never exposed and the reference cannot be tampered with.
- Downloads go through the authenticated backoffice endpoint only. The path is re-confined
  inside the uploads root on every request (defence in depth against path traversal).
- A `file` field marked **Sensitive Data** is encrypted like any other sensitive value; its
  download is denied (and the value masked as `*****`) for users without the *Sensitive Data*
  permission — mirroring the entry-list masking.
- Uploads are written only after the submission validates and is stored. Soft-deleting a form into the Recycle Bin keeps its files intact so restoring works; files are removed automatically when the entry or form is permanently deleted (or the Recycle Bin is emptied), and rolled back if the submission fails or the form does not store entries — so there are no orphaned files.
- The upload endpoint enforces the field's `accept` (extensions and MIME wildcards such as `image/*` or `application/pdf`), `maxSize` (MB), and `maxFiles` (`multiple`) settings on the server, independent of any client-side checks.
- A built-in dangerous-extension deny-list (executables, scripts, HTML, SVG, Razor/PHP) is always enforced, and magic-byte content verification (JPG, PNG, GIF, WEBP, PDF, ZIP/Office) plus null-byte checks for text files (TXT, CSV, JSON) reject spoofed file extensions.

### Storage location (`v2.3.1+`)

By default files are stored under `umbraco/Data/uTProSimpleFormUploads` in the app's
**content root**. You can point this elsewhere with `uTPro:Feature:Form:FileUploadsPath`:

```json
{
  "uTPro": {
    "Feature": {
      "Form": {
        "FileUploadsPath": "D:\\shared\\form-uploads"
      }
    }
  }
}
```

- An absolute path is used as-is; a relative value is resolved against the content root.
- Empty (the default) keeps `<ContentRoot>/umbraco/Data/uTProSimpleFormUploads`.
- Intended for **load-balanced / multi-app** deployments (e.g. a separate backoffice app and
  website app on a shared database): point every app at the **same folder** so an upload
  received by one app can be downloaded from another. Keep it **outside `wwwroot`** — the files
  are still only served through the authenticated download endpoint, never as static content.
- The path-traversal confinement still applies: downloads are re-confined inside this root on
  every request.

## Rate limiting & anti-spam (`v2.3.0+`)

The public submit endpoint is protected by a built-in **per-IP + per-form** fixed-window rate limiter, enabled by default. It runs first in the [submission pipeline](public-apis.md#extending-the-submission-pipeline-iformsubmissionhandler-v230), so throttled requests are rejected before any work is done and nothing is stored.

Partitioning by *IP + form alias* means a flood on one form can't lock visitors out of your other forms. When the limit is exceeded the endpoint returns **HTTP 429** with a "Too many submissions" message.

Configure it under `uTPro:Feature:Form:RateLimit` in `appsettings.json`:

```json
{
  "uTPro": {
    "Feature": {
      "Form": {
        "RateLimit": {
          "Enabled": true,
          "PermitLimit": 5,
          "WindowSeconds": 60
        }
      }
    }
  }
}
```

| Key | Default | Description |
|---|---|---|
| `Enabled` | `true` | Turns per-IP/form throttling on or off. |
| `PermitLimit` | `5` | Maximum submissions allowed per window, per IP + form. |
| `WindowSeconds` | `60` | Length of the fixed window in seconds. |

> **Behind a reverse proxy or load balancer**, the limiter needs the *real* client IP — otherwise every visitor shares the proxy's IP and the limit throttles everyone as one. Make sure the host forwards the client IP. In uTPro, enable the `uTPro:ForwardedHeaders` section (see the uTPro Configurations doc); in a custom host, configure ASP.NET Core forwarded headers yourself.

For custom anti-spam (captcha, honeypot, blocklists) add your own `IFormSubmissionHandler` - see [Extending the submission pipeline](public-apis.md#extending-the-submission-pipeline-iformsubmissionhandler-v230).
