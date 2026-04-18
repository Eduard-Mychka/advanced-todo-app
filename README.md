# Advanced Todo List

A modern, feature-rich todo list application built with React, TypeScript, and Tailwind CSS.

![React](https://img.shields.io/badge/React-18.3-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-blue)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38bdf8)
![Vite](https://img.shields.io/badge/Vite-8.0-646cff)

## 🚀 [Live Demo](https://advanced-todo-topaz.vercel.app)

## Features

- **Task Management**: Add, edit, delete, and complete tasks
- **Priority Levels**: Organize tasks by Low, Medium, or High priority with color-coded badges
- **Categories**: Group tasks into custom categories
- **Due Dates**: Set deadlines for your tasks
- **Search & Filter**: Quickly find tasks with real-time search and filter by status (All/Active/Completed)
- **Sorting Options**: Sort tasks by date, priority, or alphabetically
- **Statistics Dashboard**: Track total tasks, active tasks, completed tasks, and high-priority items
- **LocalStorage Persistence**: Your tasks are automatically saved and persist across sessions
- **Responsive Design**: Beautiful UI that works on desktop and mobile devices
- **Smooth Animations**: Hover effects and transitions for better UX

## Tech Stack

- **React 18** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first styling
- **Vite** - Fast build tool and dev server
- **LocalStorage API** - Data persistence

## Getting Started

### Prerequisites

- Node.js 18+ and npm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Eduard-Mychka/advanced-todo-app.git
cd advanced-todo-app
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Usage

1. **Add a Task**: Enter task details, select category, priority, and optional due date, then click "Add Task"
2. **Complete a Task**: Click the checkbox next to a task to mark it as complete
3. **Edit a Task**: Hover over a task and click the edit icon
4. **Delete a Task**: Hover over a task and click the delete icon
5. **Change Priority**: Click the priority icon to quickly set a task to high priority
6. **Search**: Use the search bar to filter tasks by text or category
7. **Filter**: Select "All", "Active", or "Completed" to filter tasks by status
8. **Sort**: Choose sorting method - by date, priority, or alphabetically
9. **Clear Completed**: Remove all completed tasks at once

## Project Structure

```
advanced-todo-app/
├── src/
│   ├── App.tsx          # Main application component
│   ├── main.tsx         # Application entry point
│   └── index.css        # Global styles with Tailwind directives
├── public/              # Static assets
├── index.html           # HTML template
└── package.json         # Dependencies and scripts
```

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Author

Created by Eduard Mychka

## Acknowledgments

Built with modern web technologies and best practices for a smooth development experience.
