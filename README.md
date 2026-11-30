# Binding‑Of‑Isaac‑Rebirth‑Patch
**Author:** IntersectScholar

## 🎮 One‑click power‑up for *The Binding of Isaac: Rebirth*

A single, battle‑tested repository that **fixes long‑standing bugs, re‑balances the toughest runs, and adds lightweight trainer tools**—all without messing with the original game files. Install in seconds, play instantly, and keep the experience pure.

---

## 🚀 Quick Start

| Step | Action |
|------|--------|
| 1️⃣ | **Download** the latest patch package | <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge&logo=download" alt="Download"></a> |
| 2️⃣ | Extract the zip into your *Binding of Isaac: Rebirth* folder (the same directory that contains `isaac.exe`). |
| 3️⃣ | Run `PatchLauncher.exe` – it will automatically apply fixes, balance tweaks, and enable the trainer overlay. |
| 4️⃣ | Launch the game as usual. All changes are reversible – run `PatchLauncher.exe –restore` to go back to vanilla. |

> **Tip:** Keep the `PatchLauncher.exe` next to the game executable; it checks for updates every launch.

---

## ✨ What’s Inside

| Category | Highlights |
|----------|------------|
| **Bug Fixes** | - Fixed the “Missing Item” crash on Windows 10/11.<br>- Resolved the “Save Corruption” issue after using the *Glowing Hourglass*.<br>- Patched NPC AI freeze on low‑end GPUs. |
| **Balance Tweaks** | - Re‑scaled **Mom's Knife** damage to match current meta.<br>- Adjusted **The Lost** starting health for fairer early runs.<br>- Rebalanced shop prices for *The Void* items. |
| **Trainer Features** | - Real‑time **HP/Health Bar** overlay (toggle with **F9**).<br>- **Item Unlocker** (press **Ctrl+U** to toggle any item in the current run).<br>- **Gold Multiplier** (set a custom multiplier in ``). |
| **Save Editor** | - Simple `save-editor.exe` to edit health, items, and floor progress without launching the game. |
| **Compatibility** | Works with the official Steam, GOG, and Epic releases. No anti‑cheat conflicts. |

---

## 📂 Repository Layout

```
Binding-Of-Isaac-Rebirth-Patch/
├─ PatchLauncher.exe          # Core installer/restore utility
├─                 # Editable trainer settings
├─ fixes/                     # Individual .dll patches
│   ├─ CrashFix.dll
│   └─ SaveFix.dll
├─ balance/                   # JSON files with tweak values
│   └─ item_balances.json
├─ trainer/                   # Overlay & hotkey binaries
│   ├─ Overlay.exe
│   └─ ItemUnlocker.dll
└─ docs/                      # Detailed changelog & FAQ
    └─ README_Tech.md
```

---

## 📚 Documentation & Support

* **Changelog** – `docs/CHANGELOG.md` (full list of each patch version).
* **FAQ** – `docs/FAQ.md` (common questions about conflicts, DLC compatibility, etc.).
* **Discord** – Join the community at **discord.gg/isaac‑mods** for live help and feature requests.

---

## ⚖️ License

This patch is released under the **MIT License**. You may redistribute, modify, or incorporate it into personal mod packs, provided you retain the original attribution to IntersectScholar.

---

## ⭐️ Show Your Support

If the patch improves your runs, consider starring the repo or sharing a link on Reddit’s r/bindingofisaac. Your feedback drives future updates!

---

*Happy ripping!*

---

<a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/🚀%20Get%20the%20Patch-Now%20-%20brightgreen?style=for-the-badge" alt="Get the Patch"></a>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```