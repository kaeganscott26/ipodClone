# nano iPod Clone

A browser-based media player styled after the iPod nano. Import and play local
audio and video files without uploading them to a server.

## Features

- Import audio and video from the file picker or by drag-and-drop
- Browse separate Music and Videos libraries
- Play, pause, seek, skip, shuffle, and repeat media
- Navigate with the click wheel or keyboard
- Open video tracks in a separate browser window
- Keep imported media local to the current browser session

## Architecture

This is a static web application built with HTML, CSS, and vanilla JavaScript. Vite
provides the development server and creates the production build.

```text
index.html  Defines the iPod shell, screen views, wheel controls, and media elements
styles.css  Styles the device, display, controls, and responsive layout
app.js      Owns app state and handles navigation, imports, and playback
```

### Application and view state

`app.js` maintains the imported `tracks`, the current `activeIndex`, active screen
(`view`), selected library type (`libraryKind`), menu selection (`selectedIndex`),
and shuffle/repeat preferences. The screen is composed of view sections in
`index.html`; `setView()` activates the selected section and updates the status
bar. Wheel buttons, keyboard controls, and screen menus call the same navigation
and playback functions.

### Media lifecycle

1. The file input or drop zone passes selected `File` objects to `importFiles()`.
2. MIME types and file extensions classify files as audio or video.
3. `URL.createObjectURL()` creates a local URL for each file; a temporary media
   element reads its duration.
4. The track is stored in the in-memory library. `playTrack()` selects the matching
   `<audio>` or `<video>` element, loads the URL, and starts playback.
5. Resetting the library pauses playback and revokes its object URLs.

There is no backend or persistent storage: the library is cleared on page reload.
Supported formats and playback depend on the browser and its available codecs.
Video is opened in a separate browser window.

## Requirements

Install [Node.js](https://nodejs.org/) and npm.

## Install dependencies

Run from the repository root:

```sh
npm install
```

## Develop

Start Vite's development server:

```sh
npm run dev
```

Open the local URL printed by Vite. The server supports hot reloading as files
change.

## Build and package for production

Create the optimized static production bundle:

```sh
npm run build
```

Vite writes the production-ready files to `dist/`. Deploy the contents of `dist/`
to any static web host; no application server or backend is required.

## Run the production build locally

After building, serve the bundle with Vite's preview server:

```sh
npm run preview
```

This is for local verification, not a production hosting server.
