# can-rw

> A can bus reader and writter device that can read SAEJ1939 messages.

**Author:** leogoca
**License:** MIT
**Created:** 2026

---

## Project Structure

```
can-rw/
├── hardware/
│   ├── kicad/              ← KiCad schematic & PCB files
│   ├── libraries/
│   │   ├── symbols/        ← Project-specific schematic symbols (.kicad_sym)
│   │   ├── footprints/     ← Project-specific PCB footprints (.pretty/)
│   │   └── 3dmodels/       ← STEP / WRL 3-D models
│   ├── fabrication/        ← Gerbers, drill files, BOM, pick-&-place
│   └── exports/            ← PDF schematics, STEP assemblies, renders
├── firmware/
│   ├── src/                ← Main application source (.cpp / .c)
│   ├── include/            ← Header files
│   ├── lib/                ← Local libraries
│   └── platformio.ini      ← PlatformIO build configuration
├── software/               ← Host-side utilities & tools
├── docs/                   ← Documentation, datasheets, notes
└── scripts/                ← Build helpers & automation
```

---

## Getting Started

### Hardware (KiCad)

1. Install [KiCad](https://www.kicad.org/) 7 or later.
2. Open `hardware/kicad/can-rw.kicad_pro` in KiCad.
3. The project automatically loads symbols from `hardware/libraries/symbols/`
   and footprints from `hardware/libraries/footprints/` via the
   `sym-lib-table` and `fp-lib-table` files included in the repo.

### Firmware (PlatformIO)

1. Install [VS Code](https://code.visualstudio.com/) + [PlatformIO IDE](https://platformio.org/install/ide?install=vscode).
2. Open the `firmware/` folder in VS Code.
3. Edit `platformio.ini` to select your target board.
4. Click **Build** or run `pio run`.

---

## Hardware Libraries

| Path | Contents |
|------|----------|
| `hardware/libraries/symbols/` | Project schematic symbols (`.kicad_sym`) |
| `hardware/libraries/footprints/` | Project PCB footprints (`.pretty/` dirs) |
| `hardware/libraries/3dmodels/` | 3-D models referenced by footprints |

The `sym-lib-table` and `fp-lib-table` use **relative paths** via KiCad's
`${KIPRJMOD}` variable — the project works on any machine after cloning.

---

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-change`
3. Commit changes: `git commit -m "feat: describe change"`
4. Push and open a Pull Request.

---

## License

This project is licensed under the **MIT License**.
See [LICENSE](LICENSE) for details.
