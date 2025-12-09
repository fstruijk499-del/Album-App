# Album of the Day PWA

## Overview
A Progressive Web App for tracking and logging your daily album listening journey. Built with pure HTML, CSS, and JavaScript - no backend required. All data is stored in localStorage.

## File Structure
```
/
├── index.html           # Main HTML page
├── style.css            # All styles
├── script.js            # Application logic
├── manifest.webmanifest # PWA manifest
├── service-worker.js    # Service worker for offline support
├── icon-192.svg         # 192x192 PWA icon (vinyl record)
└── icon-512.svg         # 512x512 PWA icon (vinyl record)
```

## Features
- Add, edit, delete album entries
- Track album name, artist, cover URL, release year, listen date, rating (0-10), and notes
- Filter albums by year
- Search albums
- Sort by date or rating
- Statistics view (average rating, total albums, best/worst year)
- Fixed header with back-to-top button
- PWA support for iPhone/Android installation
- Dark purple theme with gradient background

## Running the App
The app is served with Python's built-in HTTP server:
```bash
python3 -m http.server 5000
```

## Technical Notes
- 100% frontend - no backend needed
- Data persists in localStorage with key "albumOfTheDay"
- Service worker caches all assets for offline use
- SVG icons are vinyl records with purple accent colors
- Responsive design for mobile and desktop
