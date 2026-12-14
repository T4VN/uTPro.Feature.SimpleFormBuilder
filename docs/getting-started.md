> **Rendered documentation:** [docs.utpro.dev](https://docs.utpro.dev/uTPro.Feature.SimpleFormBuilder/) is the canonical, always-current home of this page.

# Getting Started

[← Back to README](../README.md)

## Install via NuGet

```bash
dotnet add package uTPro.Feature.SimpleFormBuilder
```

On first run, uTPro Form automatically creates its database tables and seeds a sample **Contact Us** form. No manual SQL or configuration needed.

## Framework / Umbraco compatibility

| Umbraco | .NET | Package target |
|---|---|---|
| 17 & 18 | .NET 10 | `net10.0` |
| 19 | .NET 11 | `net11.0` |

The package ships a dedicated version line per Umbraco major (`17.x`, `18.x`, `19.x`).

## Where It Lives in the Backoffice

After install, a new **uTPro Form** item appears in the top (blue) section menu.

> **Access:** custom sections are governed by user-group permissions. Grant the **uTPro Form** section to a user group under **Users → User groups → _group_ → Sections → Choose → uTPro Form**, then reload the backoffice. See [Security & Permissions](security.md).

The section uses a familiar two-pane layout:

![Forms list](../Image/Screenshots/form-list.png)

- **Left panel (Forms tree)** - lists all forms and nested folders:
  - **+** next to `Forms` opens **New Form** and **New Folder...**.
  - **⋯ (Options)** next to `Forms` offers **Reload** and **Import** (create a form from an exported JSON file).
  - Hovering any **folder** reveals **⋯** (**New Form**, **New Subfolder...**, **Edit / Move**, **Delete**).
  - Hovering any **form** reveals **⋯** (**Edit**, **Entries**, **Move to folder...**, **Export**, **Move to Recycle Bin**).
  - **Recycle Bin** sits beneath the forms (with an item-count badge when non-empty), followed by a divider and **Security**.
- **Main area** - a **Create** button, an **Import** button, a **filter** box, and the forms table (`Name`, `Alias`, `Folder`, `Entries`, `Status`, `Actions`: Edit / Entries / Move / Export / Trash). Selecting a form opens it; users without edit rights jump straight to its **Entries**.

## Building your first form

1. Open the **uTPro Form** section
2. Click **Create** (main area) or **+** (left panel)
3. Give it a **Name** and **Alias** (the alias is what you use in code)
4. Add **Groups** to organize fields into sections
5. Inside each group, add **Columns** (12-column grid) and drop **Fields** into them
6. Configure each field: type, label, placeholder, validation, etc.
7. Set the **Success Message**, optional **Redirect URL**, and **Email Notification**
8. Save

![Form settings](../Image/Screenshots/form-settings.png)

Your form is ready to [render on the front-end](rendering.md). Submissions land in the **Entries** view with search, date-range filters, paging, and CSV/ZIP export:

![Entries](../Image/Screenshots/entries.png)

## Folders & Recycle Bin

Organize forms into multi-level folders (`v17.6.0+` / `v18.6.0+`):

- **Create & nest folders:** click **+** on `Forms` -> **New Folder...**, or hover any folder -> **⋯** -> **New Subfolder...**.
- **Move & reparent:** use **Move** (or **⋯** -> **Move to folder...**) on a form, or **Edit / Move** on a folder to rename it or change its parent folder.
- **Delete a non-empty folder:** leaving **Also move all subfolders and forms inside to Recycle Bin** unchecked moves direct children up to the parent folder and removes the folder. Checking it soft-deletes the entire folder subtree into the Recycle Bin.

![Delete Folder dialog](../Image/Screenshots/delete-folder.png)

- **Recycle Bin (Trash):** soft-deleted folders and forms appear in **Recycle Bin** (`?view=trash`), where you can **Restore**, **Delete permanently**, or **Empty Recycle Bin**. Restoring a folder restores its subfolders and forms together; restoring a form whose original folder was deleted places it at the root. Soft-deleted forms cannot be submitted or served via public APIs, and uploaded files are removed only on permanent deletion.

![Recycle Bin](../Image/Screenshots/recycle-bin.png)

## Copy / Paste (Groups, Columns, Fields)

The builder can copy a whole **group**, **column** or **field** and paste it elsewhere — even into a different form.

- Copy buttons sit on each group/column/field; **Paste** buttons appear only when the clipboard holds a matching item.
- Backed by the browser's **`localStorage`**, so the copied item survives navigating between forms and even a full page reload. Copying a different item type swaps what the Paste buttons offer.
- On paste, all internal IDs are regenerated and colliding field `name`s are de-duped (`_copy`, `_copy2`, …) so submissions never clash.
