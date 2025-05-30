# Guide for Downloading and Setting Up VS Code

Welcome to the **Visual Studio Code Download and Setup Guide**. This document provides step-by-step instructions on how to download, install, and configure Visual Studio Code (VS Code) on **Windows** and **macOS**.

---

## Installing VS Code on Windows

### 1. Download the Installer  
- Visit the official website: [https://code.visualstudio.com/](https://code.visualstudio.com/)  
- Click on the **“Download for Windows”** button to start the download.

### 2. Run the Installer  
- Double-click the downloaded `.exe` file.  
- Accept the license agreement.  
- Choose the destination folder (or leave it as default).  
- Enable the following options:  
  - “Add to PATH”  
  - “Register Code as an editor for supported file types”  
  - “Add ‘Open with Code’ action to Windows Explorer file context menu”  
- Click **Install**.

### 3. Launch VS Code  
- After the installation, ensure **“Launch Visual Studio Code”** is checked.  
- Click **Finish**.  
- VS Code will open and is ready for use.

---

## Installing VS Code on macOS

### 1. Download the Installer  
- Navigate to [https://code.visualstudio.com/](https://code.visualstudio.com/)  
- Click on **“Download for macOS (Universal)”**.  
- The `.zip` file will begin downloading.

### 2. Install VS Code  
- Open the `.zip` file to extract **Visual Studio Code.app**.  
- Drag the **Visual Studio Code.app** file into the **Applications** folder.

### 3. Add VS Code to PATH (Optional but Recommended)  
- Launch **Visual Studio Code**.  
- Open the **Command Palette** using `Cmd + Shift + P`.  
- Search for and select: **Shell Command: Install ‘code’ command in PATH**.  
- You can now open VS Code from the terminal using: `code .`

---

## Post-Installation Setup

### 1. Install Extensions  
Some commonly recommended extensions:  
- **Python**  
- **Prettier – Code Formatter**  
- **Live Server**  
- **ESLint**  
- **C/C++** (for C/C++ development)

To install:  
- Click the **Extensions** icon on the sidebar, or press `Ctrl + Shift + X` (Windows) / `Cmd + Shift + X` (macOS).

### 2. Customize Settings  
- Open **Settings** via:  
  - `File > Preferences > Settings` (Windows)  
  - `Code > Preferences > Settings` (macOS)  
- Adjust configurations such as theme, font size, and tab preferences.

### 3. Set Default Terminal (Optional)  
- Open **Settings** and search for: `Terminal > Integrated > Default Profile`  
- Choose your preferred shell (e.g., **Git Bash**, **PowerShell**, **zsh**).

---

## Troubleshooting

- **VS Code not opening:** Restart your system and try again.  
- **`code` command not found in terminal:** Ensure the shell command was properly added to the PATH.  
- **Extensions not installing:** Verify your internet connection or check for proxy/firewall settings.