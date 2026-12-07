🎨 Color Panel

A self-installing screen color grading toolbox for Hyprland and X11.

star this repo please :P

Linux • Hyprland • X11

support • features • installation • known issues • credits
Support
Display Server	Support Status
Hyprland 0.57+	Supported (Uses Lua IPC)
Hyprland (Older)	Supported (Uses keyword IPC)
X11	Supported (Brightness & Gamma via xrandr)
Wayland (Other)	Not Supported
macOS / Windows	Not Supported

Important Notes:

    Zero-Hassle Setup: This app is designed to be installed via double-click. You do not need to touch your configuration files manually.

    X11 Limitations: X11 only supports brightness and gamma/RGB manipulation. Advanced compositor shaders are exclusive to Hyprland.

    Safety First: The installer automatically creates a .bak-colorpanel backup before modifying your Hyprland config.

Installation

Download both files from this repository and place them in the same folder:

    colorpanel.py (The core application)

    install-colorpanel.desktop (The installer shortcut)

To Install:

    Right-click install-colorpanel.desktop and select "Allow executing" or "Trust and launch" (your file manager may ask you to mark it as secure/trusted).

    Double-click install-colorpanel.desktop.

The app will open, install itself to your app library, and configure your system to automatically restore your colors at every login.
Features

Implemented

    Live GUI with 100ms debounce (see changes as you drag)

    8 Quick Presets (Vibrant, Warm, Cool, Night, High contrast, Brighter shadows, Grayscale)

    Sliders for Brightness, Contrast, Saturation, Gamma, and Temperature

    Individual Red, Green, and Blue gain adjustments

    Invert Colors toggle

    Auto-restore colors at login (Hyprland shader or XDG autostart)

    Smart shader swapping (prevents Hyprland from ignoring identical file paths)

    Self-cleaning uninstaller (--remove)

Coming Soon

    Multi-monitor per-display color profiles

    Custom shader importing

Known Issues

    X11 lacks full saturation/contrast support (limitation of xrandr gamma).

    GTK4 must be installed; the GUI will not launch without it.

    If the GUI doesn't open, check your system logs or run python3 colorpanel.py --test.

Fixes

GUI won't launch?

    Ensure you have Python 3 and GTK4 installed (e.g., sudo pacman -S python-gobject gtk4).

    Open Terminal.

    Run the test command:
    python3 colorpanel.py --test

    Check the output for missing dependencies.

Tips

    If your screen colors suddenly stop applying on Hyprland, try running python3 colorpanel.py --apply to force a refresh.

    You can always remove the app and reset your colors by running python3 ~/.local/share/colorpanel/colorpanel.py --remove in your terminal.

    If you have an older Hyprland version that doesn't support the new Lua IPC, the app will automatically fall back to the legacy keyword method.

Credits

    The Hyprland team for the compositor and IPC.

    The X11/xrandr developers.

    Everyone who contributed and tested on different hardware!

🎨 A beautiful color experience ❤️
