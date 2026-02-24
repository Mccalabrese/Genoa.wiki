⚡ Rust Wayland Power

Welcome to the Rust Wayland Power wiki. This repository houses a custom suite of Rust-based system utilities, TUI applications, and deployment scripts designed to manage a highly customized, multi-session Wayland environment (Arch Linux).

Built from the ground up to handle dynamic power management, complex displays, and a keyboard-centric workflow, this project is the backbone of my daily driver setup.
⚠️ Development Status: Summer 2026 Freeze

Current Status: Maintenance Mode / Paused

If you are cloning this repo or opening an issue, please note that major development is currently frozen until the summer. I am a Computer Engineering student, and this semester's load of electrical and optical physics, multivariable calculus, and core engineering courses is taking 100% of my bandwidth to maintain a 4.0.

I am daily-driving this setup, but non-critical bug fixes and feature development are on hold.

🗺️ Roadmap & Known Issues

Here is the current state of the tooling and the hit-list for the summer rewrite:

1. The Hyprland Deprecation (Pending)

I am heavily considering dropping Hyprland support entirely. Niri has proven to be incredibly stable, and an iGPU-only Sway session handles my battery-optimized workflows perfectly. Hyprland is currently introducing unnecessary friction and edge-case bugs that I don't have a personal use-case for anymore. The future stack will likely be streamlined to Niri, Sway, and GNOME.

2. TUI & Application Status

    Calendar TUI (cal-tui): Currently a Work in Progress. The underlying engine and recurrence logic are being built, but the interface is not finished.

    Finance TUI (finance-tui): Bugged. The application is currently failing to save watchlist stocks to disk. Needs a patch to the local storage logic.

    Music Player: The YouTube Music integration is dead. I am currently transitioning the stack to use a local/alternative player (Pear), but the integration scripts and Waybar modules have not been fully updated to reflect this change yet.

3. Desktop Environment Bugs

    Sway Installation Script: Bugged. The installer currently fails to generate the Sway launch script for non-NVIDIA machines. If you are installing this on an Intel/AMD-only system, you will need to manually write the Sway launch variables.

    Sway Sidebar: Bugged. When media is actively playing, the music module causes the sidebar to miscalculate its geometry, cutting off the bottom of the screen.

Documentation and setup guides will be updated alongside the codebase this summer. Feel free to fork and tinker, but beware of the rough edges.