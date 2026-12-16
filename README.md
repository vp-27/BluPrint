# BluPrint

A browser-based room and storage planner. Sketch room layouts, organize spaces into separate rooms, and use movable boxes to plan shelves, racks, drawers, and other storage.

## Features

- **Room organization:** Add, rename, select, and delete rooms.
- **Layout canvas:** Draw straight lines or freehand dividers, then place and move storage boxes.
- **Box details:** Set each box's dimensions and title, and keep an item list inside it.
- **Excel import and export:** Save room layouts to an `.xlsx` workbook or import a saved workbook.
- **Local persistence:** Room layouts are saved in the browser so they remain available after a refresh.

## Run locally

Requires Node.js and npm.

```bash
git clone https://github.com/vp-27/BluPrint.git
cd BluPrint
npm install
npm run dev
```

Other commands:

```bash
npm run build
npm run lint
npm run preview
```

## Built with

React 18, Vite, Konva, React-Konva, SheetJS (xlsx), Framer Motion, and Lucide.

## Data and backups

BluPrint stores room names and canvas elements in the browser's `localStorage`; it does not sync plans to an account or remote database. Clearing the browser's site data removes locally saved layouts. Export an Excel workbook to keep a separate backup or move a plan to another browser.
