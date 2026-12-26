# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.0] - 2026-12-26

### Added

- Scanning of installed programs when creating and editing a group. Programs are split into categories: **"Programs from Microsoft Store"** and **"User-installed programs"**. Service system apps are hidden.
- The group window now has two tabs: **"Desktop shortcuts"** and **"Installed programs"**. A program can be added to a group even if it has no desktop shortcut.
- Sending several groups to the desktop at once: mark groups with checkboxes, right-click and choose **"Desktop shortcut"**.
- The app entity is now called a **"group"** instead of a "widget". Old data and shortcuts keep working.
- A shared `data/` folder for source runs and the portable build. Old data files are moved automatically.

### Changed

- Creating desktop shortcuts and opening items run in the background — the window no longer freezes.
- Desktop shortcut scanning is faster: shortcuts are resolved in batches through PowerShell with timeouts.
- App version: 3.0.

### Fixed

- Group shortcuts are created correctly both in the installed build and when running from source.
- Shortcut resolving no longer blocks the interface.

## [2.0.1] - 2026-08-21

### Fixed

- Bug fixes.

## [2.0.0] - 2026-08-21

### Added

- Items can now be removed from a widget without deleting the files on disk — mark them with checkboxes and confirm the deletion.
- Items inside a widget can now be reordered by drag & drop or with the **Move Up** / **Move Down** buttons using the `Alt+Up` / `Alt+Down` keyboard shortcuts; the new order is saved.
- A desktop shortcut for a widget can now be created with the **Create Shortcut** button in the widget window or with the `Alt+K` shortcut in the main window.
- When deleting a widget, you can now choose between **"Delete Widget Completely"** and **"Delete Only Shortcut"**.

## [1.0.0] - 2026-08-16

### Added

- Create custom widgets that group desktop items by project, category, or any other criteria.
- Launch files, folders, and applications directly from widgets.
- Give items custom display names without renaming the original files.
- Add any files and folders from your hard drive to a widget.
- Use keyboard shortcuts for common actions.
- Use the app with screen readers (NVDA, JAWS, Narrator).
- Switch the interface language between the available languages.
- Check for updates automatically on startup.
