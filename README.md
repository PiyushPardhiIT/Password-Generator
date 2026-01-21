# Password Generator

A simple and interactive password generator built with React and Vite. Generate secure passwords with customizable length and character options.

## Features

- 🔐 Generate random passwords instantly
- 📏 Adjustable password length (6-100 characters)
- 🔢 Option to include numbers
- 🔣 Option to include special characters (!@#$%^&\*-\_+=[]{}~`)
- 📋 One-click copy to clipboard
- 🎨 Clean and intuitive UI with Tailwind CSS

## Demo

The application provides a simple interface where you can:

1. Adjust the desired password length using the range slider
2. Toggle numbers and special characters checkboxes
3. Copy the generated password with a single click

## Tech Stack

- **React** - UI library
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **ESLint** - Code quality

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository

```bash
git clone https://github.com/yourusername/password-generator.git
cd password-generator
```

2. Install dependencies

```bash
npm install
```

3. Start the development server

```bash
npm run dev
```

The app will open in your browser at `http://localhost:5173`

## Build for Production

```bash
npm run build
```

This creates an optimized build in the `dist` folder.

## Project Structure

```
src/
├── App.jsx          # Main password generator component
├── App.css          # Component styles
├── main.jsx         # React entry point
├── index.css        # Global styles
└── assets/          # Static assets
```

## How It Works

The password generator uses:

- React hooks (`useState`, `useCallback`, `useEffect`, `useRef`) for state management
- Random character selection from a pool of letters, numbers, and special characters
- Clipboard API for copy functionality
- Tailwind CSS utility classes for responsive design

## License

This project is open source and available under the MIT License.

## Contributing

Feel free to fork this project and submit pull requests for any improvements!
