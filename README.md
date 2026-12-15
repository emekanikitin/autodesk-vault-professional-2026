<h1 align="center">Autodesk Vault Professional 2026 - CAD Data Management for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-23a5d5?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Autodesk Vault Professional 2026 - product data management, revision control, bill of materials, CAD check-in check-out</i></p>

<p align="center"><img src="./assets/cover.png" alt="Autodesk Vault Professional 2026 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://emekanikitin.github.io/autodesk-vault-professional-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a multi-level bill of materials comparison view in the BOM tab that highlights quantity and part-number differences between two revisions.
* Fixed a check-in failure that occurred when a file's containing folder had been renamed by another user during the same session.
* Improved checkout response time on large assemblies by caching item relationships locally during the first property load.
* Removed the legacy Item Master export option from the Tools menu; use the BOM Export command instead.
* Added support for previewing STEP and JT files directly in the Vault Explorer preview pane without a local CAD application.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3.1 | 2025-11-18 | BOM comparison view, checkout caching, STEP and JT previews |
| 2026.3 | 2025-10-07 | Folder rename check-in fix, item relationship refresh |
| 2026.2.2 | 2025-08-26 | Property sync latency fix, numbering scheme import |
| 2026.2 | 2025-07-15 | Lifecycle state editor, bulk item link, search filters |
| 2026.1 | 2025-05-20 | Vault Server install rollback, SQL connection pooling |

## Core features

* Revision control across CAD files, with automated revision bumping driven by lifecycle state transitions.
* Multi-user check-in and check-out with file locking, undo checkout, and conflict detection on save.
* Bill of materials tracking that links drawing parts lists to item records and propagates quantity edits.
* Item master management with part numbering schemes, custom properties, and where-used queries.
* Drawings and model file previews in Vault Explorer, including title block property extraction.
* Lifecycle and workflow definitions with state-based permissions and transition rules per file category.
* Search and saved queries across file properties, item attributes, and full-text content.
* Windows authentication integration with Active Directory groups mapped to Vault roles.

## Migration from previous versions

Vault Professional 2026 migrates the Vault database schema and item numbering schemes forward automatically on first connect, but the legacy Item Master export path is gone, so any scheduled exports should be redirected to the BOM Export command before upgrading. Custom lifecycle definitions and workflow state names are preserved, though category-based permission overrides need to be reviewed because a small number of state flags changed meaning in the 2026 schema.

Take a full backup of the Vault database and the file store through the ADMS Console before running the server upgrade, then install the 2026 server and client, connect with the site administrator account, and let the schema migration complete. Export your numbering schemes and category definitions to XML first so they can be re-imported if a rollback is needed, and verify that all clients are at 2026 before allowing check-ins.

## FAQ
​
### Can Vault Professional 2026 run alongside an earlier Vault server version?

No. A 2026 client must connect to a 2026 server, and the database schema is upgraded in place during the first administrator login after installation.

### Which CAD applications can check files into Vault Professional 2026?

The Vault add-ins cover Inventor, AutoCAD, AutoCAD Mechanical, and Civil 3D, with file-level check-in and checkout also available for any file type through Vault Explorer.

### How are part numbers assigned when items are created from a drawing?
​
Items inherit their number from the numbering scheme assigned to the file category, and you can override the generated value on the item creation dialog before the record is saved.

### What happens to checked-out files if the Vault server is taken offline?

Files remain in the local working folder and stay locked to the user who checked them out; check-in resumes once the server is reachable again, and other users cannot modify those files in the meantime.

## Notes

Autodesk, Vault, Inventor, AutoCAD, Civil 3D, and STEP are trademarks or registered trademarks of Autodesk, Inc. JT is a trademark of Siemens. This page is an independent release-notes summary and is not affiliated with or endorsed by Autodesk.

<!-- m:3a74fffded -->

