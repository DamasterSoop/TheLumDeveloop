# Studio Environment

## Operating System
- Fedora Linux 44
- Architecture: x86_64
- Session: Wayland

## Hardware Graphics
- Integrated GPU: Intel UHD Graphics
- Intel driver: i915
- Dedicated GPU: NVIDIA GeForce MX250 (GP108M)
- NVIDIA driver: nouveau

## Game Engine
- Godot: 4.7.2
- Installation: Fedora RPM
- Binary: /usr/bin/godot

## Official Studio Launcher
- Path: ~/.local/bin/studio-godot
- GPU selection: DRI_PRIME=1
- Execution: /usr/bin/godot

## Verification
- Godot version successfully verified.
- DRI_PRIME=1 graphical launch tested.
- No visual distortion observed during manual testing.

## Important Notes
- Do not modify GPU drivers without authorization.
- Use studio-godot instead of launching Godot directly.
- GPU selection has not yet been independently verified.
- Graphical access from the claude user must be configured
  and tested separately.
