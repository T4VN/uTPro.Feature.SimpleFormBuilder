> **Rendered documentation:** [docs.utpro.dev](https://docs.utpro.dev/uTPro.Feature.SimpleFormBuilder/) is the canonical, always-current home of this page.

# Public APIs

[← Back to README](../README.md)

REST endpoints for headless or hybrid use cases. These are **anonymous** and bypass backoffice roles — enable them deliberately.

## Submit a form (always available)

```http
POST /api/utpro/simple-form/submit
Content-Type: application/json

{
  "alias": "contact-us",
  "data": { "name": "Jane", "email": "jane@example.com", "message": "Hello!" }
}
```

### Submitting file uploads (`v2.1.0+`)

Forms that contain a `file` field submit as **`multipart/form-data`** so the files travel
with the submission. The built-in front-end script does this automatically; to call it
yourself, send:

- `alias` — the form alias
- `data` — a JSON string of the non-file field values
- one part per file, named `file:{fieldName}` (e.g. `file:cv`); when **Allow multiple files** (`multiple`) is enabled, send multiple parts with the same `file:{fieldName}` name

```http
POST /api/utpro/simple-form/submit
Content-Type: multipart/form-data; boundary=...

alias=contact-us
data={"name":"Jane","email":"jane@example.com"}
file:cv=<binary>
```

Files are validated server-side against the field's `accept` / `maxSize` settings and are
only written to disk once the whole submission validates and is stored — a failed or
abandoned submit never leaves orphaned files. The JSON form above still works for
file-less submissions (backward compatible).

Stored files live **outside `wwwroot`** (under `umbraco/Data/uTProSimpleFormUploads`)
and are **not** publicly accessible. In an entry they are recorded as a
`utpro-file:{fileName}|{token}` reference, where `{token}` is an encrypted path — the
client never sees the real location. Downloading is only possible through the
authenticated backoffice endpoint below.

## Get form definition (opt-in per form: *Enable Render API*)

```http
GET /api/utpro/simple-form/render/{alias}
```

## Get form entries (opt-in per form: *Enable Entries API*, sensitive data always masked)

```http
GET /api/utpro/simple-form/entries/{alias}?skip=0&take=20
```

> ⚠️ Enabling the Entries API exposes that form's submissions (sensitive fields masked) to anyone who knows the alias. Use with care.

## Backoffice-only: file download & ZIP export (`v2.1.0+`)

These endpoints live on the **backoffice management API** and require a valid backoffice
login (they are **not** anonymous). Sensitive file fields require the *Sensitive Data*
permission — otherwise the file is treated as masked and denied.

**Download a single uploaded file** (streams the stored file; `index` is optional, zero-based, defaulting to `0` for multi-file fields):

```http
GET /umbraco/management/api/v1/utpro/simple-form/entry-file?entryId={id}&fieldName={name}&index=0
```

**Export all matching entries as CSV** — single UTF-8 CSV (with BOM and spreadsheet formula-injection protection) across all filtered rows. Sensitive values are masked for users without the *Sensitive Data* permission:

```http
POST /umbraco/management/api/v1/utpro/simple-form/export-entries-csv
Content-Type: application/json

{ "formId": 1, "search": null, "dateFrom": null, "dateTo": null }
```

**Export all entries as a ZIP** — one folder per entry (named by its id), each containing
that entry's CSV row and any uploaded files. Accepts the same filters as the entries list:

```http
POST /umbraco/management/api/v1/utpro/simple-form/export-entries-zip
Content-Type: application/json

{ "formId": 1, "search": null, "dateFrom": null, "dateTo": null }
```

In the backoffice these are surfaced by the file download button on each entry and by the
**Export → Export data (CSV)** and **Export → Export data + files (ZIP)** actions in the entries toolbar.

### Folders & Recycle Bin management API (`v17.6.0+`)

All folder and Recycle Bin endpoints live under `/umbraco/management/api/v1/utpro/simple-form` and use `POST`:

| Route | Purpose | Required permission |
|---|---|---|
| `/folders` | List folders visible to the current user | `canEdit` or `canViewEntries` |
| `/folder-save` | Create, rename, or reparent a folder | `canEdit` |
| `/folder-delete` | Delete a folder (`deleteContents: false` promotes children; `true` soft-deletes subtree) | `canEdit` |
| `/form-move` | Move a form to a folder or root | `canEdit` on that form |
| `/trash` | List soft-deleted folders and forms | `canEdit` |
| `/restore-form` | Restore a form from the Recycle Bin | `canEdit` |
| `/restore-folder` | Restore a folder and its contents from the Recycle Bin | `canEdit` |
| `/permanent-delete-form` | Permanently delete a form, its entries, and its uploaded files | `canEdit` |
| `/permanent-delete-folder` | Permanently delete a folder subtree | `canEdit` |
| `/empty-trash` | Permanently delete all items in the Recycle Bin | `canEdit` |

## Extending the submission pipeline (`IFormSubmissionHandler`) (`v2.3.0+`)

Every submission — whether it arrives as JSON or `multipart/form-data` — runs through a small pipeline **after the request is parsed but before the entry is stored**. You can plug in your own steps for captcha verification, anti-spam, or per-submission custom-field validation, without touching the package or the HTTP pipeline.

Implement `IFormSubmissionHandler` and register it in DI. The submit endpoint resolves **all** registered handlers, runs them ordered by `Order` (ascending), and returns the first failing result — stopping the submission before anything is saved.

```csharp
using uTPro.Feature.SimpleFormBuilder.Models;
using uTPro.Feature.SimpleFormBuilder.Services;

public sealed class TurnstileSubmissionHandler : IFormSubmissionHandler
{
    // Lower runs first. Use a low value for gatekeepers (rate limit),
    // higher values for field-specific validation.
    public int Order => 100;

    public async Task<FormSubmissionResult> HandleAsync(
        FormSubmissionContext context, CancellationToken cancellationToken)
    {
        // Only act on forms that actually contain a turnstile field, etc.
        var token = context.Data.TryGetValue("cf-turnstile-response", out var t) ? t : null;
        if (string.IsNullOrEmpty(token) /* || !await VerifyAsync(token) */)
            return FormSubmissionResult.Reject("Captcha verification failed.");

        return FormSubmissionResult.Continue;
    }
}
```

```csharp
// In a composer / Program.cs
builder.Services.AddTransient<IFormSubmissionHandler, TurnstileSubmissionHandler>();
```

**`FormSubmissionContext`** gives each handler the resolved `Form` (only enabled forms reach the pipeline), the submitted `Data` (field name → value), the `IpAddress`, `UserAgent`, and the current `HttpContext`.

**`FormSubmissionResult`** is either:

- `FormSubmissionResult.Continue` — let the submission proceed.
- `FormSubmissionResult.Reject("message"[, statusCode])` — stop it; the message is returned to the submitter and the status code defaults to `400`.

### Built-in rate limiting

A rate-limiting handler ships enabled by default (it runs first, `Order = int.MinValue`) and throttles the public submit endpoint per **IP + form alias**. Configure it under `uTPro:Feature:Form:RateLimit` — see [Security & Permissions → Rate limiting](security.md#rate-limiting--anti-spam-v230).

> Behind a reverse proxy, per-IP limiting only works if the host resolves the real client IP. In uTPro, enable the `uTPro:ForwardedHeaders` section (see the uTPro Configurations doc).

## Post-submit workflows (`IFormSubmittedHandler`) (`v17.6.0+`)

After a submission validates and is persisted, the submit endpoint runs all registered `IFormSubmittedHandler` implementations ordered by `Order` (ascending). Errors in a post-submit handler are logged and do not fail the submission response.

```csharp
using uTPro.Feature.SimpleFormBuilder.Models;
using uTPro.Feature.SimpleFormBuilder.Services;

public sealed class WebhookSubmittedHandler : IFormSubmittedHandler
{
    public int Order => 200;

    public Task HandleAsync(FormSubmittedContext context, CancellationToken ct)
    {
        // Send context.Form / context.Data to CRM, Slack, etc.
        return Task.CompletedTask;
    }
}

// Register in DI
builder.Services.AddScoped<IFormSubmittedHandler, WebhookSubmittedHandler>();
```

## Import / Export

![Import / Export](../Image/Screenshots/import-export.png)

Forms can be moved between environments as JSON (definition only — **no entries, no IDs, no timestamps**).

- **Export** — from the editor toolbar, a form row, or the sidebar **⋯** menu. Downloads `{alias}.form.json`. If the open form has unsaved changes you're asked to save first.
- **Import** — from the list toolbar or sidebar **Options** menu. Always creates a **new** form; if the alias already exists it is auto-suffixed (`-copy`, `-copy-2`, …).

Requires edit permission (`canEdit`).
