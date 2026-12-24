# Accessible LMS Prototype – Neurodivergent Learning Assistant

ICT620 IT Capstone Project, Murdoch University.

A React prototype of a university learning management system (LMS) page, designed with
accessibility features for neurodivergent students. The sample course is **ICT513 Data Analytics**.

**Live demo:** https://ict620-lms.onrender.com/

Related project: [ict620-browser-extension](https://github.com/shuvo130/ict620-browser-extension)
(AI Chrome extension: Task Break Down, Summarise Text, Guided Notes).

> This is a standalone demonstration. It is not connected to Murdoch's live LMS,
> authentication or student records. Some links are placeholders.

## Features

- Course navigation with expandable weekly sections
- **Mark as Done** for activities (stored in the browser session only)
- Collapsible left and right side panels
- Floating, draggable **accessibility toolbar**:
  - Font type and font size
  - Text colour and selection highlight colour
  - Text-to-speech (uses the browser's built-in speech)
  - Focus mode to reduce visual distractions
  - Reset to default

## Run locally

Requires Node.js 20 or later.

```bash
npm install
npm run dev
```

Then open the address shown in the terminal (usually http://localhost:5173).

Other commands:

| Command | Purpose |
|---|---|
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |

## Deploy on Render (Static Site)

- Build command: `npm install && npm run build`
- Publish directory: `dist`

## Tech stack

React 19, Vite, plain CSS.

## Known limitations

- Activity completion and toolbar settings may reset after a page refresh.
- The OpenDyslexic option may fall back to Arial.
- Text-to-speech voice and availability depend on the browser and operating system.

## Project structure

| Path | Purpose |
|---|---|
| `src/App.jsx` | Page layout, course content and accessibility toolbar |
| `src/App.css`, `src/index.css` | Styles |
| `src/main.jsx` | React entry point |
| `public/` | Static assets (icons) |
