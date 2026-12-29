# ScriptForge

ScriptForge is a web application that generates software installation scripts for Linux. Pick a distribution, select the applications you want, and get a ready-to-run Bash script that installs them with the distribution's package manager.

Built as an academic project for an Operating Systems 2 course.

## Features

- Support for **Ubuntu** (`apt`), **Fedora** (`dnf`) and **Arch Linux** (`pacman`)
- Catalog of 62 applications in 9 categories
- Automatic distro detection, with a warning on unsupported systems
- Script preview, copy to clipboard and download as `.sh`
- Data-driven catalog: apps, categories, distros and package names live in the database

## Tech stack

| Layer    | Technology |
|----------|------------|
| Frontend | HTML, CSS, JavaScript, jQuery 3.5 (AJAX), Bootstrap 4.6, Bootstrap Icons |
| Backend  | PHP 8.0+ with `mysqli` |
| Database | MySQL / MariaDB |

## Project structure

```
.
├── assets/
│   ├── css/style.css
│   ├── img/              # app icons (<slug>.svg) and team photos
│   └── js/script.js      # UI logic and AJAX calls
├── backend/
│   ├── get_apps.php      # lists active apps with their categories
│   ├── get_distros.php   # lists distros and detects the current one
│   ├── get_script.php    # builds the installation script
│   └── mysql_connect.php # database connection settings
├── public/
│   └── index.html        # application page
└── scriptforge.sql       # database schema and seed data
```

## Getting started

### Prerequisites

- PHP 8.0 or later, with the `mysqli` extension (`mysqlnd` driver)
- MySQL or MariaDB
- Internet access in the browser (libraries are loaded from CDNs)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Arthur-Manzatto/ScriptForge.git
   cd ScriptForge
   ```

2. Create and seed the database. The dump creates the `scriptforge` database itself:

   ```bash
   mysql -u root -p < scriptforge.sql
   ```

3. Set your credentials in `backend/mysql_connect.php`. The defaults are host `localhost`, user `root` and an empty password, which suit a local XAMPP setup only.

4. Start a server **from the repository root**, so that `public/`, `assets/` and `backend/` are all reachable:

   ```bash
   php -S localhost:8000
   ```

5. Open <http://localhost:8000/public/index.html>.

With XAMPP, copy the project into `htdocs/` and open `http://localhost/ScriptForge/public/index.html`.

## Usage

1. Select your distribution (preselected when detected).
2. Toggle the applications you want.
3. Open the side panel and click **Confirm**.
4. Review the script, then copy it or download it.
5. Run it:

   ```bash
   bash scriptforge-ubuntu-YYYY-MM-DD.sh
   ```

Example output for Ubuntu with Git and VLC:

```bash
#!/usr/bin/env bash
set -e

# Distro: Ubuntu
sudo apt install -y git vlc
```

Always read a script before running it.

## API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`  | `/backend/get_apps.php` | Active apps with category name and slug |
| `GET`  | `/backend/get_distros.php` | `distros`, `detected_distro` and `warning` |
| `POST` | `/backend/get_distros.php` | Active packages for `selected_distro` |
| `POST` | `/backend/get_script.php` | `distro`, `apps`, `packages` and `script` |

`get_script.php` takes form data:

```bash
curl -X POST http://localhost:8000/backend/get_script.php \
  -d "selected_distro=1" \
  -d "selected_apps[]=git" \
  -d "selected_apps[]=vlc"
```

Distro IDs in the seed data: `1` Ubuntu, `2` Fedora, `3` Arch.

## Database

| Table        | Purpose |
|--------------|---------|
| `categories` | App categories |
| `apps`       | Application catalog, identified by `slug_app` |
| `distros`    | Supported distros and their install commands |
| `packages`   | Package name(s) of each app on each distro |
| `users`      | Reserved; not used by the application yet |

### Adding an application

1. Insert a row into `apps` with a unique `slug_app` (lowercase letters, digits and hyphens).
2. Insert one row into `packages` for each distro that supports it.
3. Add the icon as `assets/img/<slug_app>.svg`.

## Known limitations

- **Distro detection is server-side.** PHP reads `/etc/os-release` on the machine hosting the application, so it matches the visitor's system only when both are the same machine.
- **Some packages need extra sources.** Chrome, Brave and VS Code, among others, are not available from every distro's default repositories. Some Arch entries are AUR packages, which `pacman` cannot install.
- **One failure stops the whole installation.** All packages are passed to a single install command, so an unavailable package prevents the others from being installed.
- **No package index refresh.** On Ubuntu, run `sudo apt update` before the script.

## Team

- [Arthur Manzatto](https://github.com/Arthur-Manzatto)
- [Eduardo Scudeler](https://github.com/EduardoScudeler07)
- [Lucas Cirino](https://github.com/0utLunar)
