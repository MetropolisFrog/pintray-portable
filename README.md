# clipboard-pin-tray

Clipboard history that stays small: last 30 copies plus ten slots you pin by hand.

## What it does

- `Ctrl+Shift+V` opens the list at the cursor, `Enter` pastes the highlighted item.
- `Ctrl+1..0` pastes pinned slots directly, no menu.
- Images are stored as PNG under `%LOCALAPPDATA%\clipboard-pin\blobs`, plaintext goes to `history.db`.
- `--no-images` keeps text only for small VMs.

## Usage

1. Run `clipboard-pin.exe`.
2. Copy something, press `Ctrl+Shift+V`, pick the entry with arrows or by typing.
3. Pin an entry with `Ctrl+P` — it moves to the top block and never expires.

## Notes

- ~1.1 MB, .NET 8 self-contained, x64.
- History capped at 30 + 10 pinned, nothing leaves the machine.
- Works with RDP sessions; clipboard sync is not affected.

## License

MIT
