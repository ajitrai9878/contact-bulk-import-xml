# Application Architecture

## Overview

Contact Bulk Import (XML) is a single Laravel 10 application with server-rendered Blade pages. One controller handles the contact list, single-record changes, bulk delete and the import. This page is based on the project's routes, dependencies and file structure.

## System diagram

```mermaid
flowchart TD
  browser["Browser"] --> web["routes/web.php"]
  web --> controller["ContactController"]
  controller --> views["Blade views in resources/views/contacts"]
  controller --> xml["XML reading with SimpleXML"]
  controller --> model["Contact model"]
  xml --> model
  model --> db[("Database")]
```

## Main modules

| Module | Responsibility | Key files |
| --- | --- | --- |
| Routing | Maps the home page and the `contacts` route group to the controller | `routes/web.php` |
| Contacts | List, store, edit, update, delete, bulk delete and import | `app/Http/Controllers/ContactController.php` |
| Data model | Represents a contact record | `app/Models/Contact.php`, `database/migrations/2025_02_16_040124_create_contacts_table.php` |
| Views | Contact page, list and shared layout | `resources/views/contacts/`, `resources/views/layouts/`, `resources/views/master.blade.php` |
| Helpers | Shared functions loaded by Composer | `app/Helpers/globalHelper.php` |

## Contact routes

| Method | Path | Action |
| --- | --- | --- |
| GET | `/` and `/contacts` | `index` |
| POST | `/contacts/import` | `import` |
| POST | `/contacts/store` | `store` |
| GET | `/contacts/edit` | `edit` |
| POST | `/contacts/update` | `update` |
| DELETE | `/contacts/delete` | `delete` |
| DELETE | `/contacts/bulk-delete` | `bulkDelete` |

## Import flow

This is the intended flow, as shown by the import route, the SimpleXML requirement and the contact model. Validation and duplicate handling are not described here.

```mermaid
sequenceDiagram
  actor User
  participant Page as Contacts page
  participant Controller as ContactController
  participant Model as Contact model
  participant DB as Database
  User->>Page: Choose an XML file
  Page->>Controller: POST /contacts/import
  Controller->>Controller: Read contacts from the XML
  Controller->>Model: Save contacts
  Model->>DB: Write to the contacts table
  Controller-->>Page: Return the result
```

## Data model

```mermaid
erDiagram
  CONTACTS
  USERS
  PERSONAL_ACCESS_TOKENS
  PASSWORD_RESET_TOKENS
  FAILED_JOBS
```

`CONTACTS` is the project's own table; its columns are defined in the contacts migration. The other tables come from the standard Laravel migrations. No relation between contacts and users is documented here.

## Outside services

No third-party service integration is visible in the project's own files. Guzzle and Axios are included as standard Laravel dependencies.

## Roles and access

The project defines no separate user roles. The API routes file has the standard Laravel `/user` route, which uses Sanctum authentication.

## Deployment

The repository has no deployment pipeline or container files. The setup steps in the [README](README.md) cover a manual installation.

## Known limits and suggested improvements

- The test folder has only Laravel's example tests. Add tests for the import, including empty, malformed and large XML files.
- Document the expected XML format and add a sample file.
- Move the import logic into its own service class, and consider a queued job for large files.
- Upgrade Laravel and the other dependencies to supported versions.
