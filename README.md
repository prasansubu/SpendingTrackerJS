# SpendingTracker JS

A modern, offline-first web application for tracking expenses and spending habits. Built with pure HTML, CSS, and JavaScript.

## Description

Spendr is a sleek, dark-themed spending tracker that runs entirely in your browser. It features a beautiful interface with real-time calculations, category management, filtering, and data export capabilities. All data is stored locally in your browser's localStorage.

## Features

- **Modern UI**: Beautiful dark theme with smooth gradients and animations
- **Income & Expense Tracking**: Track both income and expenses with categories
- **Category Management**: Create custom categories or use predefined ones
- **Date-based Filtering**: Filter transactions by date range and category
- **Data Export/Import**: Export to CSV or JSON, import from JSON for backups
- **Local Storage**: All data stays in your browser - completely offline
- **Real-time Calculations**: Automatic balance, income, and expense totals
- **Edit & Delete**: Full CRUD operations on transactions
- **Sample Data**: Load sample transactions to test the app

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Node.js (for running the local server)
- npm (comes with Node.js)

### Installation

1. Clone or download this project
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   npm install
   ```

### Running the Application

To start the local web server and open the app:

```bash
npm start
```

This will:
- Start a local HTTP server on port 3000
- Automatically open the app in your browser
- Navigate to http://localhost:3000

Alternative commands:
```bash
npm run dev     # Same as npm start
npm run serve   # Start server without opening browser
```

You can also simply open `index.html` directly in your browser, but using the server is recommended for the best experience.

## Project Structure

```
SpendingTrackerJS/
├── index.html        # Main application file with UI
├── script.js         # JavaScript application logic
├── package.json      # Project configuration and dependencies
├── README.md         # This file
└── .github/
    └── copilot-instructions.md  # Copilot configuration
```

## Usage

The application provides a full-featured spending tracker interface:

### Adding Transactions
1. Select transaction type (Income/Expense)
2. Enter the amount
3. Choose or create a category
4. Select a date (defaults to today)
5. Add an optional note
6. Click "Add" to save

### Managing Categories
- Select from existing categories in the dropdown
- Create new categories by typing in the "+ add" field
- Categories are automatically saved and available for future use

### Filtering & Viewing
- Filter by category, date range, or both
- View real-time balance, income, and expense totals
- Sort transactions by date (newest first)
- Edit or delete individual transactions

### Data Management
- **Export**: Download your data as CSV or JSON
- **Import**: Upload a JSON backup to restore data
- **Sample Data**: Load example transactions to test the app
- **Clear Data**: Remove all transactions or filtered transactions

### Data Storage
All data is stored locally in your browser using localStorage. Your data:
- Never leaves your browser unless you export it
- Persists between browser sessions
- Is private and secure
- Can be backed up using JSON export

## Contributing

This is a complete spending tracker application. You can extend it with additional features like:

- Advanced reporting and charts
- Budget tracking and alerts
- Multiple currency support
- Data synchronization with cloud services
- Mobile-responsive improvements
- Dark/light theme toggle
- Recurring transactions
- Transaction tags and search

## Technical Details

- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **Storage**: Browser localStorage API
- **Server**: Node.js with http-server for development
- **No dependencies**: Runs entirely in the browser
- **Responsive**: Works on desktop and mobile devices

## License

MIT License