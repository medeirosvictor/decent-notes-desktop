# Decent Notes Desktop

Wails-based desktop application for Windows. Same Pip-Boy UI as the web app, runs locally as a native window.

## Quick Start

```bash
cd decent-notes-desktop
wails dev    # Run in development mode
# OR
wails build # Build production .exe
```

**Note:** Requires the server running on `http://localhost:5050`

## Tech Stack

| Tool | Version |
|------|---------|
| Wails | 2.x |
| Go | 1.25 |
| React | 19 |
| TypeScript | 5.x |

## Building

```bash
wails build              # Build production .exe
wails build -nsis       # Build with NSIS installer
```

Output: `build/bin/decent-notes-desktop.exe`

## Configuration

The desktop app connects to `http://localhost:5050` by default. To change, modify the API calls in the frontend code.

## Features

- Native Windows window
- Same UI as web app (Pip-Boy theme)
- Keyboard navigation
- Sound effects
- Customizable colors

## Requirements

- [WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) (usually pre-installed on Windows 10/11)
- Go 1.25+
