# 🛢️ Local SQL Playground

A lightweight, serverless SQL compiler that runs entirely in your browser. Built for learning SQL, testing queries, and visualizing database schemas without the need for complex backend setups.

## ✨ Features

- **100% Client-Side**: Runs locally in your browser using WebAssembly (via sql.js). No data leaves your machine.
- **📱 Fully Responsive**: Optimized layout for both Desktop (side-by-side) and Mobile (stacked) views.
- **Syntax Highlighting**: Integrated CodeMirror editor for a professional coding experience.
- **Instant Presets**: One-click loading of sample databases:
  - 🏢 **Corporate**: Employees, Departments, Roles.
  - 🎓 **School**: Students, Courses, Enrollments.
  - 🛒 **Store**: Products, Orders, Inventory.
- **Import/Export**:
  - Upload existing `.sqlite` or `.db` files.
  - Rename your database directly in the UI.
  - Download your modified database to save your progress.
- **Schema Visualization**: Automatically detects and displays tables and columns.
- **Shortcuts**: Press `Shift + Enter` to execute queries instantly.

## 🚀 Quick Start

Since this is a single-file application, there is no build process required.

1. Download the `sql_playground.html` file.
2. Open the file in any modern web browser (Chrome, Firefox, Edge, Safari).
3. Start coding!

> **Note:** An internet connection is required on the first load to fetch the libraries (Tailwind, sql.js, CodeMirror) from CDNs. After that, it functions in the browser memory.

## 🛠️ Tech Stack

This project was built using a minimalist approach—no Node.js, no Webpack, just raw web technologies.

- **Engine**: sql.js (SQLite compiled to WebAssembly).
- **UI Styling**: Tailwind CSS (via CDN).
- **Code Editor**: CodeMirror 5 (for SQL syntax highlighting).
- **Icons**: FontAwesome.
- **Logic**: Vanilla JavaScript (ES6+).

## 📖 Usage Guide

### Running Queries

Type your SQL in the editor and click **Run** (or press `Shift + Enter`).

```sql
SELECT * FROM employees WHERE salary > 50000;
```

### Mobile vs Desktop

- **Desktop**: The view is split, with the editor on the left and results on the right.
- **Mobile**: The view stacks vertically. The editor takes the top portion, and results appear below.

### Renaming & Saving

The database exists only in your browser's RAM. If you refresh the page, data is reset.

1. Click the database name in the header to rename your file (e.g., `my_project.sqlite`).
2. Click **Export** to save the file to your device.
3. Next time, click **Import** and select that file to resume.