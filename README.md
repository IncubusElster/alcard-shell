# Alcard Shell

The Cardputer Wayland Shell and its polkit-authorized radio helper build from one Cargo workspace. Clone this repository recursively to obtain the pinned Alcairn libraries and icon assets. Building requires Rust, pkg-config and the xkbcommon development package.

```sh
cargo test --locked --all-targets
cargo build --locked --release --bin alcard-shell --bin alcard-radio-helper
```

The Alcard packaging repository supplies the APKBUILD. In its prepared Alpine aarch64 builder, set `ALCARD_SHELL_SOURCE` to the absolute path of this checkout and run `bash scripts/build-shell-apk.sh build shell`.

The Shell APK installs the Shell, the radio helper, the action in `data/org.alcard.radio.policy` and the runtime icons from the shared library checkout. The graphical session package starts the compositor, supervises Shell and the polkit agent, and provides the file chooser portal. Session locking and graphical authorization each have their own package.

Copyright (C) 2026 Alcard contributors. Original software uses GPL-3.0-or-later. See [LICENSE](LICENSE). The shared libraries retain their font and dependency notices.

Shell lists the standalone Foot terminal in the application menu. It skips the service launchers `footclient.desktop` and `foot-server.desktop`. Custom launchers with other desktop IDs remain visible.
