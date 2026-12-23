# Contact Bulk Import (XML)

A small Laravel application for managing a contact list and adding many contacts at once from an XML file. It is for developers who want a compact example of file import and record management in Laravel 10.

## Features

- Contact list page, which is also the home page
- Bulk import of contacts through a dedicated import route
- XML reading with PHP's SimpleXML extension, declared as a project requirement
- Add a single contact
- Edit and update a contact
- Delete one contact
- Bulk delete for removing several contacts in one request

## Tech stack

| Area | Technology |
| --- | --- |
| Language | PHP 8.1 or later |
| Framework | Laravel 10 (`^10.10`) |
| XML | PHP SimpleXML extension |
| Views | Blade templates |
| Front-end tooling | Vite 5, Axios 1.6 |
| Data access | Eloquent models and Laravel migrations |
| Development tools | PHPUnit 10, Laravel Pint, Laravel Sail |

## Architecture

```mermaid
flowchart LR
  user["Browser"] --> routes["Web routes"]
  routes --> controller["ContactController"]
  xml["XML file"] -->|"import"| controller
  controller --> model["Contact model"]
  model --> db[("contacts table")]
  controller --> views["Blade views"]
  views --> user
```

See [APPLICATION-ARCHITECTURE.md](APPLICATION-ARCHITECTURE.md) for the modules, import flow and data model.

## Project structure

```text
app/
  Helpers/globalHelper.php                 Shared helper file, autoloaded by Composer
  Http/Controllers/ContactController.php   Contact and import actions
  Models/Contact.php                       Contact model
database/migrations/                       Contacts table and Laravel default tables
resources/views/
  contacts/                                Contact page and list views
  layouts/                                 Shared head and scripts
  master.blade.php                         Main layout
routes/web.php                             Contact routes
```

## Getting started

Follow the steps under [Project Setup](#project-setup) below. Two additions:

- Enable the PHP SimpleXML extension before you install the dependencies.
- After installing them, generate the application key, then start the local server once the migrations have run:

```sh
php artisan key:generate
php artisan serve
```

## Status

Built in February 2025 as a small, self-contained project, with no changes since. Review and update the dependencies before use.

---

<p align="center">
    <a href="https://laravel.com" target="_blank">
        <img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo">
    </a>
</p>

## Project Setup

### **Requirements**
- PHP 8.1 required

### **Installation Steps**
1. **Create `.env` file from `.env.example`**  
   ```sh
   cp .env.example .env
2. Make changes to APP_URL and ASSET_URL accordingly.

3. Install dependencies
    ```sh
    composer install
    
    composer update

4. DB configuration

    Set in .env file
    
 5. DB migration 
     ```sh
        php artisan migrate
