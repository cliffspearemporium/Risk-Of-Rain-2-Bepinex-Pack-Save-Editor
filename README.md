# Risk‑Of‑Rain‑2 BepInEx Pack Save Editor

**Author:** cliffspearemporium

A lightweight, open‑source editor for managing BepInEx save files in *Risk of Rain 2*.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Building from Source](#building-from-source)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The Save Editor provides a simple graphical interface to view, edit, import, and export player save data created by the BepInEx mod framework. It is designed for modders and players who want quick access to their progression without manually editing JSON files.

---

## Features

- **Read & display** all standard BepInEx save fields.
- **Edit** character level, items, unlocked achievements, and more.
- **Import / export** saves in JSON format for backup or sharing.
- **Cross‑platform** (Windows, macOS, Linux) binaries built with .NET 6.
- **Open source** – fully transparent code on GitHub.

---

## Installation

1. Download the latest release from the page below.
2. Extract the archive into your `Risk of Rain 2\BepInEx\plugins` folder.
3. Run `RiskOfRain2SaveEditor.exe`.

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/">
    <img src="https://img.shields.io/badge/Download‑Latest%20Release-blue?style=for-the-badge" alt="Download">
 </a>
</div>

---

## Usage

1. Launch the editor.
2. Click **Open** and navigate to your `save.json` (usually located in `BepInEx\config`).
3. Modify the desired fields.
4. Press **Save** to write changes back to the file.

All changes take effect the next time the game loads.

---

## Building from Source

```bash
# Clone the repository
git clone https://github.com/yourusername/Risk-Of-Rain-2-BepInex-Pack-Save-Editor.git
cd Risk-Of-Rain-2-BepInex-Pack-Save-Editor

# Restore packages and build
dotnet restore
dotnet publish -c Release -r win-x64 --self-contained false
```

The compiled binaries will appear in `bin/Release/net6.0-windows/publish`.

---

## Contributing

Contributions are welcome! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the improvement.

For major changes, open an issue first to discuss the proposed modifications.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/">
    <img src="https://img.shields.io/badge/Get%20Started-Now-green?style=for-the-badge" alt="Get Started">
 </a>
</div>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```