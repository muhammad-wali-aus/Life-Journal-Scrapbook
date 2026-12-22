# My Life Journal

A personal journal and scrapbook for collecting memories, writing entries, and keeping photos, videos, and audio together in one place. The interface is designed with a warm, paper-inspired aesthetic and works on desktop and mobile layouts.

## Features

- **Journal entries** — create, edit, and delete memories; add a title, date, mood, and written content.
- **Life chapters** — organise entries into named chapters and filter the journal by chapter.
- **Memory history** — browse entries chronologically and filter by year and month.
- **Search** — find entries from the journal sidebar.
- **Media vault** — import photos, videos, and audio, browse them by type, and attach media to journal entries.
- **Scrapbook editing** — arrange attached media on an entry, change captions, and adjust media layering.
- **Calendar** — browse dates, add custom notes or events, and import calendar events from an `.ics` file.
- **Profile customisation** — set a display name, subtitle, profile photo, avatar shape, and card alignment.
- **ZIP backup and restore** — export journal data and stored media into a device package, then restore it later.

## Getting started

1. Download or clone this project.
2. Open `index.html` in a modern web browser.
3. Create your first journal entry or add a life chapter.
4. Use the sidebar tabs to switch between Entries, History, Files, Calendar, and Phases.

No build step or package installation is required for the current single-file version.

## Data and backups

The app stores journal information in your browser's `localStorage` and media files in browser `IndexedDB` storage. This means your journal data is kept in the browser profile on the device where you use the app; it is not automatically synchronised between devices.

To make a backup:

1. Open **Device Package (.zip Sync)**.
2. Choose **Download .ZIP Package**.
3. Keep the downloaded ZIP somewhere safe.

To restore a backup, open the same panel, choose **Restore from .ZIP**, and select a ZIP package previously exported by the app.

**Important:** Clearing browser site data, using a different browser profile, or moving to another device can make locally stored data unavailable. Export ZIP backups regularly, especially before clearing browser data or changing devices. The ZIP package contains journal data and media files included in the app's media vault.

## Technologies

- HTML
- Tailwind CSS (loaded from the CDN)
- Vanilla JavaScript
- IndexedDB and `localStorage` for browser-side storage
- JSZip for ZIP backup and restore
- Google Fonts (Inter, Playfair Display, and Caveat)
- Font Awesome icons

An internet connection is required for the externally hosted CSS, fonts, icons, and JSZip library to load as currently configured.

## Project structure

```text
.
└── index.html    # Complete journal application
```

## Notes

- This is a browser-based personal journal, not an account-based cloud service.
- Backups are user-managed; keep copies of your ZIP files in a safe location.
- The app does not include a hosted database or automatic cross-device sync.

