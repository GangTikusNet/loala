<p align="center"><img src="assets/logo.png" width="96" alt=""></p>

# Loala

<p>
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/GangTikusNet/loala?label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-x64-0078D4" alt="Windows x64">
  <img src="https://img.shields.io/badge/macOS-in%20progress-555" alt="macOS in progress">
</p>

**One local development environment for Windows and macOS.**

Web servers, databases and languages live in a single portable folder and are
managed from one window and the system tray. No system services, nothing to
configure by hand, and the same folder layout on both operating systems.

<p align="center"><img src="assets/preview.png" width="720" alt="Loala main window"></p>

## Features

- **Sites** – every folder in `www` is served at `https://<name>.localhost`, certificate included. A running Node.js, Python or Rust app is shown on its site's domain.
- **Projects** – create WordPress, Laravel, Symfony, Next.js, Nuxt, Vite, Express, FastAPI, Flask, Django or Axum (Rust) in one click with Quick app, or clone from a Git URL. Existing projects, including CodeIgniter, are detected automatically; Node.js, Python and Rust apps run from the Sites list, and a Rust project can run several programs at once.
- **Versions** – several PHP, MySQL, Node.js, Python and Rust versions side by side; install more with Quick add and switch from the menu at any time. MySQL data moves to the new series with a backup, and running Node.js, Python and Rust apps restart with the new version.
- **Share** – publish any site on a public URL through Cloudflare Tunnel, random address or your own domain.
- **Local by default** – Apache, MySQL and the other services listen on this computer only, so Windows Firewall doesn't ask about them. Allow access from other devices in Preferences when you need it.
- **Tools** – built-in terminal, editor, listening-ports view, Procfile runner and cron jobs.
- **Updates** – see what's new and update from inside Loala, with each installer checked against its SHA256. Loala also tells you when installed packages have newer versions; nothing is downloaded without you.
- **Portable** – move the folder or copy it to another machine; everything keeps working.

## Included

| Category | Packages |
|---|---|
| Web servers | Apache, Nginx |
| Databases | MySQL, PostgreSQL, MongoDB, Redis, Memcached |
| Languages | PHP, Node.js, Python, Go, Rust |
| Tools | phpMyAdmin, Adminer, Mongo Express, Mailpit, PocketBase, Composer, Git, ffmpeg, cloudflared |

## Install

Download the installer from [Releases](../../releases). Windows 10 or later, 64-bit.

Loala is not code-signed yet, so Windows SmartScreen may warn you on first run.
Choose **More info**, then **Run anyway**. To check the download, compare its
SHA256 with the value shown on the release page.

## Updating

From 1.11.0, Loala checks GitHub for new releases. Open **Update** (the download
icon at the top of the window) to see what's new and choose **Update now**.
Loala downloads the installer, checks its SHA256, and restarts after updating.
Automatic updates can be turned on in the same window.

You can also download the new installer and run it yourself (needed once to get
from 1.10 or earlier to 1.11.0).

- The installer finds your existing Loala and offers to update it in place.
- If Loala is running, close it from the tray icon (Exit) when asked.
- Your projects (`www`), databases (`data`), and settings (`usr`) are kept.
  Settings are also backed up to `backup\usr-before-<version>` first.
- Only `Loala.exe` and the bundled packages in `bin` are replaced.

Reinstalling the same version works the same way and is safe.
To start fresh instead, choose a different folder in the installer.

## Support

Loala is free to use. If it saves you time, you can support its development
with a donation on Saweria.

<a href="https://saweria.co/gangtikusnet"><img src="https://img.shields.io/badge/Saweria-Support%20Loala-FAAE2B?style=for-the-badge" alt="Support Loala on Saweria"></a>
