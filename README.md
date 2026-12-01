## Overview

`SCP‑Secret‑Laboratory‑Configurable‑Overlay` is an open‑source add‑on for **SCP: Secret Laboratory** that brings a flexible on‑screen display.
It lets players tailor the UI, see live game statistics, and sync data across multiple instances. The project is written in C# and works with the latest game builds.

---

## Features

- **Customizable UI** – Move, resize, and recolor panels to match your play style.
- **Real‑time statistics** – Health, ammo, round timer, player count, and more displayed instantly.
- **Scripting support** – Extend functionality with simple C# scripts or JSON‑based configs.
- **Multi‑instance synchronization** – Keep overlay data consistent when running several game windows.
- **Lightweight & performant** – Minimal impact on frame rate.
- **Open source** – Fully transparent code, contributions welcome.

---

## Installation

1. Download the latest release from the setup page.
2. Extract the archive into the game’s root folder (next to `SCP-Secret-Laboratory.exe`).
3. Run `OverlayLauncher.exe` before launching the game.
4. Adjust settings through the in‑overlay menu or edit `config.json` manually.

---

## Configuration

The overlay is driven by a single JSON file (`config.json`). Example snippet:

```json
{
 "ui": {
    "position": { "x": 10, "y": 20 },
    "size": { "width": 300, "height": 150 },
    "theme": "dark"
 },
 "stats": [
    "health",
    "ammo",
    "roundTimer",
    "playerCount"
 ],
 "scripts": [
    "customScoreboard.cs"
 ]
}
```

- **ui** – Controls placement, dimensions, and visual theme.
- **stats** – List of data points to show; add or remove as needed.
- **scripts** – Paths to additional C# scripts that will be loaded at runtime.

After editing, save the file and restart the launcher to apply changes.

---

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Implement your changes and ensure they pass existing tests.
4. Open a pull request with a clear description of the improvement.

Please follow the standard [GitHub Contributing Guidelines](https://github.com/hydraibisdesign/SCP-Secret-Laboratory-Configurable-Overlay/blob/main/CONTRIBUTING.md).

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download / Get Started

<div style="text-align:center; margin: 20px 0;">
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank" style="background:#4CAF50;color:white;padding:12px 24px;text-decoration:none;border-radius:4px;font-weight:bold;">Download Latest Release</a>
</div>

---

### Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub.
For quick questions, you can also reach out via the repository’s Discussions tab.

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```