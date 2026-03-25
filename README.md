# FocusDesk

A local-only personal productivity dashboard built with React, Vite, TypeScript, Tailwind CSS, and IndexedDB.

## Features

- **Task Management**: Create, read, update, and delete tasks with status, priority, category, and deadlines
- **Time Tracking**: Built-in timers to track actual time spent vs estimated time
- **Filtering & Sorting**: Filter tasks by status, priority, category; sort by priority, deadline, or creation date
- **Daily & Weekly Summaries**: View completed tasks and time spent in daily and weekly reports
- **Data Persistence**: All data stored locally in IndexedDB - no backend required
- **Data Import/Export**: Export tasks to JSON and import from JSON files

## Tech Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS
- **Build Tool**: Vite
- **Database**: IndexedDB via Dexie
- **Icons**: Lucide React
- **Date Handling**: date-fns

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/oussamazbair/FocusDesk.git
   cd FocusDesk
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:5173](http://localhost:5173) in your browser

## Usage

- Click "Add Sample Tasks" to populate with test data
- Use the timer buttons to track time spent on tasks
- Filter and sort tasks using the dropdown menus
- View productivity summaries in the dashboard
- Export your data as JSON for backup

## Local Development

This application runs entirely in the browser with no backend services. All data is stored locally using IndexedDB.

## Contributing

Feel free to open issues or submit pull requests for improvements!

## License

MIT License