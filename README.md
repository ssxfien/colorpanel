🎨 Color Panel

A tiny, self-installing screen color grader for Hyprland and X11.

Double-click the file. That’s it. It opens a beautiful interface, installs itself into your app library, and automatically restores your color settings every time you log in.
✨ What it does

Take total control of your display without messing with complex config files. Color Panel sits right on top of your compositor (using screen shaders on Hyprland, or GPU gamma on X11) to give you instant, live color grading:

    8 Quick Presets: Instantly switch between Vibrant, Warm, Cool, Night, High contrast, Brighter shadows, and Grayscale.

    Live Sliders: Fine-tune brightness, contrast, saturation, gamma, temperature, and individual red/green/blue gains with a 100ms debounce (see the changes as you drag).

    Invert Colors: A one-click toggle for instant dark-mode-style inversion.

🚀 Zero-Hassle Install

    Download colorpanel.py.

    Double-click it.

The first time it runs, it handles everything for you:

    Installs itself to ~/.local/share/colorpanel and creates a desktop launcher.

    Hooks into your startup so your colors survive reboots.

    Safety first: Makes a .bak-colorpanel backup before ever touching your Hyprland config.

🧠 Built for Power Users

    Hyprland 0.57+ & older: Automatically detects and uses the new Lua IPC (hyprctl eval) or falls back to the older keyword IPC.

    X11 Support: Uses xrandr to apply brightness and gamma per output.

    Silent Shader Fixes: Hyprland sometimes ignores a shader if it has the same file path. Color Panel smartly alternates between two files to ensure your changes always register.

    Logging: If anything fails, it drops a log in ~/.cache/colorpanel.log and pings you with a desktop notification.

🛠️ Terminal Commands

While it’s designed for double-clicking, you can always run it via CLI:
bash

./colorpanel.py            # Launch the GUI
./colorpanel.py --apply    # Force re-apply saved colors now
./colorpanel.py --reset    # Remove all color grading
./colorpanel.py --test     # Check dependencies and backend status
./colorpanel.py --remove   # Uninstall everything and reset colors

📋 Requirements

    Hyprland: hyprctl (bundled), Python 3, GTK4 (python-gobject, gtk4)

    X11: xrandr, Python 3, GTK4
