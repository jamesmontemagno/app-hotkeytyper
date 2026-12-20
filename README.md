# Hotkey Typer

> **Retired:** Hotkey Typer is no longer in active development, and no further active development is planned. The existing source code, [releases, and downloads](https://github.com/jamesmontemagno/app-hotkeytyper/releases) remain available. See [migration guidance](#moving-to-clipboard-next) below.

A tiny Windows Forms utility that types a predefined block of text into the currently focused application using a global hotkey. It's perfect for demos, tutorials, or any workflow where you need to reproduce long prompts quickly and naturally.

## Moving to Clipboard Next

[Clipboard Next](https://github.com/jamesmontemagno/clipboard-next) is an option for organizing and **pasting** snippets. It puts a snippet on the clipboard for you to paste; it does not reproduce Hotkey Typer's character-by-character simulated typing. An optional typing action is being explored in [Clipboard Next PR #20](https://github.com/jamesmontemagno/clipboard-next/pull/20); it is work in progress, not a shipped replacement.

1. In Hotkey Typer, save any edits and click **Stop Typing** if typing is in progress. Exit via the notification-area icon's **Exit** menu; minimizing to the tray leaves the hotkey active. If you configured Windows or another tool to start Hotkey Typer automatically, disable that startup entry. Avoid reusing its shortcut while Hotkey Typer is running, or choose a different shortcut to prevent conflicts.
2. Back up `settings.json` beside the Hotkey Typer executable in a safe location before removing or moving anything. It contains your saved snippets and settings, including the configured hotkey. If you use file source mode, also back up the separately stored source file identified by `FileSourcePath`; the settings contain its path, not its contents. Keep these backups private.
3. Review each snippet in Hotkey Typer (or the `Snippets` entries in the backup; older settings may use `PredefinedText`) and any file-source content. Copy selected text into Clipboard Next's editor, or use **Import** with [supported Markdown or plain text](https://github.com/jamesmontemagno/clipboard-next/blob/main/windows/README.md#importing-snippets). Do not import Hotkey Typer's `settings.json` as a Clipboard Next queue.
4. Plain text import creates one snippet per nonblank line. For multiline content, add it directly in the editor or use a Markdown fenced code block with **Keep each code block as one multiline snippet** enabled. Preview and review imported text, names, order, and line breaks before appending or replacing the queue. Test pasting into a blank document first; multiline text pasted into a terminal may execute commands.

<img width="644" height="422" alt="image" src="https://github.com/user-attachments/assets/9945b97b-60dc-46ec-bb7b-35f9fc34762b" />


Key features:

- **Configurable global hotkey** - customize to your preference (no default, you choose on first run)
- Human-like typing with randomized delays
- Persistent settings stored in `settings.json`
- System tray integration for unobtrusive background operation
	- Hotkey now remains active after minimizing to tray (handle recreation is auto-handled)
- Custom multi-resolution, theme-aware icon generated at runtime
	- Automatically detects Windows light/dark theme and adjusts icon colors
	- Supports multiple resolutions (16, 20, 24, 32, 48, 64px) for crisp display at all DPI scales
	- First run exports multi-size `HotkeyTyper.ico` beside the executable; replace it with your own if desired

Repository:

https://github.com/jamesmontemagno/app-hotkeytyper

Requirements

- Windows 10 or later
- .NET SDK (10.0 or later)

Clone, build, and run (PowerShell):

```powershell
git clone https://github.com/jamesmontemagno/app-hotkeytyper.git
cd app-hotkeytyper/HotkeyTyper
dotnet build
dotnet run
```

Usage

1. Start the app (see above).
2. On first run, you'll be prompted to configure your global hotkey.
3. Enter your desired text in the main window and click "Save" to save.
4. (Optional) Change your global hotkey at any time via Settings > Configure Hotkey.
5. Switch to any application and press your configured hotkey to have Hotkey Typer type the configured snippet.
6. Minimize to tray to keep the app running in the background.
	- The global hotkey remains active even after minimizing or toggling taskbar visibility.

## Configuring the Hotkey

On first run, the application will prompt you to configure your global hotkey. You can also change it at any time via the Settings menu:

- **Change hotkey**: Go to Settings > Configure Hotkey, then press your desired combination (e.g., Ctrl+Alt+F5)
- **Requirements**: 
  - Must include at least one modifier key (Ctrl, Shift, Alt, or Win)
  - Must include a primary key (letter, number, or function key)
- **Stop using the hotkey**: Exit Hotkey Typer from its tray menu; minimizing it does not unregister the hotkey.
- **Conflict handling**: If your chosen hotkey is already in use by another application, the app will notify you and revert to the previous working hotkey

The hotkey configuration is saved in `settings.json` and persists across restarts.

Notes

- Some applications or elevated processes may block automated input; run Hotkey Typer with matching elevation if needed.
- Because the app simulates keystrokes, security tools may flag it. Only run it in trusted environments.
 - The tray + taskbar icon is generated at runtime with multiple resolutions and theme-aware colors (see `IconFactory.cs`). The icon automatically adapts to Windows light/dark theme. To supply your own static icon, add an .ico file to the project and set `<ApplicationIcon>YourIcon.ico</ApplicationIcon>` in the csproj, then assign it to the tray `NotifyIcon` in `Form1`.
 - A copy of the generated multi-resolution icon is saved as `HotkeyTyper.ico` (only if the file does not already exist) for convenience.

## Typing source code & special characters

Hotkey Typer uses `SendKeys` under the hood. Certain characters have special meaning in `SendKeys` ( `+ ^ % ~ ( ) { }` ).
Previously, entering raw C# (e.g. `public void Concat<T>(params ReadOnlySpan<T> items)`) could trigger the runtime error:

```
Group delimiters are not balanced.
```

This happened because parentheses are grouping delimiters in `SendKeys` and must be escaped to be typed literally.

The app now automatically escapes these characters for you. You can paste or type source code containing:

- Parentheses: `(` `)`
- Braces: `{` `}`
- Plus / caret / percent / tilde: `+ ^ % ~`
- Tabs and newlines (converted to real Tab / Enter key presses)

If you notice any character that still fails to type correctly, open an issue with the exact snippet.

## For Developers

### Theme-Aware Message Boxes

The application uses a custom `ThemedMessageBox` class instead of the built-in `MessageBox` to respect the system dark mode theme. 

**Important:** Always use `ThemedMessageBox.Show()` instead of `MessageBox.Show()` when displaying message boxes throughout the application. This ensures consistent theming and a better user experience in both light and dark modes.

Usage:
```csharp
// Simple message
ThemedMessageBox.Show("Message text", "Title");

// With icon and buttons
ThemedMessageBox.Show("Delete this item?", "Confirm", MessageBoxButtons.YesNo, MessageBoxIcon.Question);

// With owner window
ThemedMessageBox.Show(this, "Update available!", "Info", MessageBoxButtons.OK, MessageBoxIcon.Information);
```

See `blogs/announce-hotkeytyper.md` for a longer announcement and implementation notes.
