# Overlunky‑Optimizer‑Frame‑Limiter‑Save‑Vault

**Author:** granitedeanuncover3

**Domain:** gaming‑utilities

---

## Overview

Overlunky‑Optimizer‑Frame‑Limiter‑Save‑Vault is an open‑source solution for Overlunky players who want to control the game's frame rate and keep their save files organized. By limiting FPS and providing convenient save‑file handling, it helps maintain smooth performance while protecting progress.

---

## Features

- **Frame‑rate control** – Set a maximum FPS to reduce unnecessary GPU load.
- **Save‑file management** – Automatically back up, restore, and organize saves.
- **Performance overlay** – Optional on‑screen display showing current FPS and other stats.
- **Customizable settings** – Simple configuration file for fine‑tuning.
- **Cross‑platform** – Works on Windows and Linux builds of Overlunky.
- **Community‑driven** – Open source, contributions welcome.

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive into your Overlunky installation folder.

3. Run `OverlunkyOptimizer.exe` (or the appropriate script for Linux) to start the program.

---

# Frame‑rate limit (0 = unlimited)
max_fps = 60

# Enable on‑screen overlay (true/false)
overlay = true

# Save‑file backup directory
backup_folder = "overlunky_saves_backup"

# Automatic backup interval in minutes (0 = disabled)
backup_interval = 10
```

Edit the file with any text editor, save changes, and restart the program to apply them.

---

## Usage

- **Limiting FPS:** Adjust `max_fps` in the config file to your desired ceiling.
- **Backing up saves:** The program creates a backup each time you exit Overlunky or at the interval set by `backup_interval`.
- **Restoring a save:** Open the program, navigate to the **Backup Manager** tab, select a timestamp, and click **Restore**.

All actions are logged to `optimizer.log` for troubleshooting.

---

## Contributing

Contributions are encouraged! Please fork the repository, make your changes, and submit a pull request. Follow these steps:

1. Fork the repo.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes with clear messages.
4. Open a pull request targeting the `main` branch.

Refer to the `CONTRIBUTING.md` file for detailed guidelines.

---

## License

This project is licensed under the MIT License – see the `LICENSE` file for details.

---

## Support

For questions, bug reports, or feature requests, open an issue on GitHub.

Happy gaming!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```