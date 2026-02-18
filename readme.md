# Offline Kanban Board Study (Vanilla JS)


A lightweight Kanban board built with plain HTML/CSS/JavaScript. Create tasks, edit/delete them, drag cards between columns, and keep everything saved locally (works offline).

## Features
- 3 columns: **To Do / Doing / Done**
- **Drag & drop** cards between columns (HTML5 Drag and Drop)
- **Create / Edit / Delete** tasks in a modal
- **Search** by title/description + **priority filter**
- **LocalStorage persistence** (refresh-safe, offline-friendly)
- Clean UI with responsive layout

## Tech Stack
- Vanilla JavaScript (no frameworks)
- HTML5 + CSS
- LocalStorage for persistence

## How to Run
1. Download/clone the project.
2. Open `index.html` in a browser  
   *(optional)* run a local server for best results:
   - VS Code → “Live Server” extension, or
   - `python -m http.server`

## How It Works (quick overview)
- App state is stored in an array of card objects `{ id, title, desc, col, prio, createdAt }`
- UI is re-rendered from state after every change
- State is saved to LocalStorage on render
- Uses event delegation for edit/delete actions and drag-and-drop handlers for moving cards

## Future Improvements
- Add due dates + sorting
- Add keyboard-only drag alternatives / better accessibility
- Export/import JSON
- Multiple boards (work/school/personal)

## Application Screenshots

![Application Screenshot](kanbanjs.png)