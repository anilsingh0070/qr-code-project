# QR Code Generator

A powerful and easy-to-use Node.js application that generates QR codes from URLs using an interactive command-line interface. Perfect for converting any URL into a scannable QR code format.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [File Structure](#file-structure)
- [How It Works](#how-it-works)
- [Dependencies](#dependencies)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Author](#author)

## 🎯 Overview

This project provides a simple yet efficient way to generate QR codes from URLs through a command-line interface. Users can input any URL and the application will automatically generate a QR code image that can be scanned with any QR code reader.

## ✨ Features

### Core Features
- 🔗 **URL Input** - Interactive prompt to enter any URL
- 📱 **QR Code Generation** - Converts URLs into scannable QR codes
- 🖼️ **PNG Output** - Saves QR codes as high-quality PNG images
- 💾 **URL Storage** - Automatically saves the input URL to a text file
- ⚡ **Fast & Lightweight** - Quick generation with minimal dependencies
- 🎨 **CLI Interface** - User-friendly command-line experience

### Technical Features
- **ES6 Module System** - Uses modern JavaScript import/export syntax
- **Error Handling** - Graceful error handling for invalid inputs
- **File System Integration** - Automatic file creation and management
- **Async Operations** - Non-blocking I/O operations

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** - Version 14.0.0 or higher ([Download](https://nodejs.org/))
- **npm** - Version 6.0.0 or higher (comes with Node.js)
- A terminal/command prompt (bash, zsh, cmd, or PowerShell)

To check if you have Node.js and npm installed:
```bash
node --version
npm --version
```

## 🚀 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/anilsingh0070/qr-code-project.git
cd qr-code-project
```

### Step 2: Install Dependencies

```bash
npm install
```

This will install all required packages listed in `package.json`:
- inquirer (^9.3.8)
- qr-image (^3.2.0)
- fs (built-in Node.js module)

### Step 3: Verify Installation

```bash
node index.js
```

If successful, you'll see the prompt: `? Type in your URL:`

## 📖 Usage

### Basic Usage

1. Run the application:
```bash
node index.js
```

2. Enter a URL when prompted:
```
? Type in your URL:  https://youtube.com
```

3. Press Enter and wait for the message:
```
The file has been saved!
```

4. Check your directory for:
   - `qr_img.png` - Your generated QR code
   - `URL.txt` - Your saved URL

### Example Walkthrough

```bash
$ node index.js
? Type in your URL:  https://github.com/anilsingh0070
The file has been saved!
```

After running:
- A scannable QR code image is created as `qr_img.png`
- The URL `https://github.com/anilsingh0070` is saved to `URL.txt`
- Anyone can scan the QR code to access the GitHub profile

## 📁 File Structure

```
qr-code-project/
│
├── 📄 index.js                 # Main application file
│   ├── Imports (inquirer, qr-image, fs)
│   ├── Inquirer prompt setup
│   ├── QR code generation logic
│   ├── File writing operations
│   └── Error handling
│
├── 📄 solution.js              # Reference solution for learning
│
├── 📄 package.json             # Project metadata and dependencies
│   ├── name: "2.4-qr-code-project"
│   ├── version: "1.0.0"
│   ├── dependencies
│   ├── scripts
│   └── author: "Anil"
│
├── 📄 package-lock.json        # Locked dependency versions
│
├── 📄 README.md                # Project documentation (this file)
│
├── 📄 .gitignore              # Git ignore rules
│
├── 🖼️ qr_img.png              # Generated QR code (created at runtime)
│
└── 📄 URL.txt                 # Saved URL (created at runtime)
```

### Detailed File Descriptions

#### `index.js`
The main application file containing:
- **Imports**: Loads all required modules
- **Prompt Setup**: Configures the inquirer prompt
- **Promise Handler**: Processes user input and generates QR code
- **Error Handling**: Catches and handles errors gracefully

#### `solution.js`
A reference solution file showing the correct implementation pattern.

#### `package.json`
Contains project metadata including:
- Project name and version
- List of npm dependencies
- Scripts for running the project
- Author information
- License information

#### `.gitignore` (Optional but recommended)
Prevents unnecessary files from being committed:
```
node_modules/
.DS_Store
qr_img.png
```

## 🔧 How It Works

### Step-by-Step Process

1. **User Input** → Inquirer prompts the user for a URL
2. **QR Generation** → qr-image library converts the URL to QR code
3. **Image Creation** → QR code is piped to a PNG file (qr_img.png)
4. **File Saving** → URL is saved to URL.txt using fs.writeFile
5. **Confirmation** → Success message is displayed

### Code Flow

```
Application Start
    ↓
Inquirer Prompt (Get URL)
    ↓
User Input Received
    ↓
Generate QR Image ─→ Save as qr_img.png
    ↓
Save URL ─→ Write to URL.txt
    ↓
Display Success Message
    ↓
End
```

## 📚 Dependencies

### Production Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| **inquirer** | ^9.3.8 | Interactive command-line prompts |
| **qr-image** | ^3.2.0 | QR code generation engine |
| **fs** | built-in | File system operations (Node.js) |

### Why These Packages?

- **inquirer**: Provides a user-friendly way to collect input from the CLI
- **qr-image**: Lightweight and efficient QR code generator with PNG support
- **fs**: Native Node.js module for reading/writing files

## 💡 Examples

### Example 1: YouTube URL

```bash
$ node index.js
? Type in your URL:  https://www.youtube.com/watch?v=dQw4w9WgXcQ
The file has been saved!
```

**Output Files:**
- `qr_img.png` - QR code for the YouTube video
- `URL.txt` - Contains: `https://www.youtube.com/watch?v=dQw4w9WgXcQ`

### Example 2: GitHub Profile

```bash
$ node index.js
? Type in your URL:  https://github.com/anilsingh0070
The file has been saved!
```

**Output Files:**
- `qr_img.png` - QR code for GitHub profile
- `URL.txt` - Contains: `https://github.com/anilsingh0070`

### Example 3: Custom Website

```bash
$ node index.js
? Type in your URL:  https://myportfolio.com
The file has been saved!
```

**Output Files:**
- `qr_img.png` - QR code for portfolio
- `URL.txt` - Contains: `https://myportfolio.com`

## 🐛 Troubleshooting

### Issue: Command not found - `node`

**Solution:**
- Node.js is not installed or not in PATH
- Download from [nodejs.org](https://nodejs.org/)
- Restart your terminal after installation

### Issue: `npm ERR! code ENOENT`

**Solution:**
- Run `npm install` in the project directory
- Ensure you're in the correct folder

### Issue: Permission Denied

**Solution (macOS/Linux):**
```bash
sudo chown -R $(whoami) /usr/local/lib/node_modules
npm install
```

### Issue: QR Code Not Generating

**Solution:**
- Ensure URL is valid (include http:// or https://)
- Check disk space for image creation
- Verify qr-image is installed: `npm list qr-image`

### Issue: File Already Exists

The application will overwrite existing `qr_img.png` and `URL.txt` files.

## 📝 License

ISC License - Feel free to use this project for personal and commercial purposes.

## 👤 Author

**Anil Singh**
- GitHub: [anilsingh0070](https://github.com/anilsingh0070)
- Email: Contact through GitHub

## 🎓 Learning Resources

- [Node.js Documentation](https://nodejs.org/docs/)
- [inquirer.js Documentation](https://github.com/SBoudrias/Inquirer.js)
- [qr-image GitHub](https://github.com/alexeyten/qr-image)
- [ES6 Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements!

## ⭐ Support

If you find this project helpful, please star it on GitHub!

---

**Last Updated:** June 2026  
**Version:** 1.0.0  
**Status:** Active & Maintained
