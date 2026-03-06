⚡ Rust Wayland Power

Welcome to the Rust Wayland Power wiki. This repository houses a custom suite of Rust-based system utilities, TUI applications, and deployment scripts designed to manage a highly customized, multi-session Wayland environment (Arch Linux).

Built from the ground up to handle dynamic power management, complex displays, and a keyboard-centric workflow, this project is the backbone of my daily driver setup.
## ⚠️ Development Status: Spring 2026 (Midterm Update)
**Current Status:** Active / Refactoring

I am a Computer Engineering student balancing this project with a heavy courseload (electrical/optical physics, multivariable calc, ENGR classes). After a successful midterm sprint, the core system bugs have been squashed!

### 🗺️ Roadmap
* **Calendar TUI (`cal-tui`):** Currently in active development. The underlying time-engine is built, and the UI is being wired up.
* **Window Managers:** I am officially prioritizing **Niri, Sway, and GNOME**. Hyprland is currently deprecated in this stack and its support scripts will be phased out this summer.
* **Recent Fixes:**
  * Finance TUI local storage patched.
  * Sway installer now correctly generates launch scripts for non-NVIDIA hardware.
  * Replaced the dead YouTube Music integration with Pear.
  * Fixed Sway sidebar geometry/clipping issues during media playback.