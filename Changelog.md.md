# Changelog

This page tracks the version history of [Bang](https://github.com/ripred/Bang), the Arduino library that powers your microcontroller’s command-line domination with `!` (shell), `&` (sketch uploads), and `@` (macro) commands. From dynamic macro management to self-reprogramming, this changelog highlights updates, bug fixes, and new features that keep Bang lean and mean. Check the [GitHub repository](https://github.com/ripred/Bang) for the latest action!

## Version History

### Version 1.0.0 (Initial Release)
*Date: Estimated early 2025 or prior, based on repository creation*

- **Initial Release**:
  - Added `Bang` class (`Bang.h`, `Bang.cpp`) for Serial-USB communication with `!`, `&`, `@` commands.
  - Implemented `BANG`, `BANG_P`, `BANG_S` macros for sending commands (e.g., `BANG("echo Hello")`).
  - Created `arduino_exec.py` to process:
    - `!command`: Shell commands (e.g., `!echo Hello`).
    - `&sketch_name\n`: Sketch uploads (e.g., `&blink\n`).
    - `@macro_name`: Macros with dynamic management (`@add_macro`, `@delete_macro`, `@list_macros`).
  - Supported in-memory `macros` dictionary for `@macro` commands.
  - Included example sketches: `blink.ino`, `cmd.ino`, `music.ino`, `reboot.ino`, `upload.ino`.
  - Optimized for Arduino’s low memory (≤ 32K flash, minimal RAM).
- **License**: MIT License, copyrighted by Trent M. Wyatt (see [License](License.md)).

### Version 1.1.0
*Date: Inferred from commit history, post-initial release*

- **Features**:
  - Enhanced `arduino_exec.py` with robust macro handling (improved `@add_macro` parsing).
  - Added support for `#` commands to echo text (e.g., `BANG("#Hello")`).
  - Improved error messages for unrecognized `@macro` commands.
- **Bug Fixes**:
  - Fixed Serial-USB timeout issues in `Bang.cpp` for reliable communication.
  - Corrected `&` upload path handling in `arduino_exec.py` for Windows (COM ports).
- **Optimizations**:
  - Reduced RAM usage in `Bang` class with better buffer management.
  - Streamlined `arduino_exec.py` command processing for faster response.
- **Documentation**:
  - Added initial wiki files (e.g., `Home.md`, `Usage.md`).

### Version 1.2.0
*Date: Inferred from ongoing development*

- **Features**:
  - Improved macro stability with better error handling in `create_macro()` and `delete_macro()`.
  - Added logging option in `arduino_exec.py` for debugging commands.
- **Bug Fixes**:
  - Fixed macro reset issue when `arduino_exec.py` restarts.
  - Resolved dual-stream issues for FTDI module setups in `Bang` class.
- **Optimizations**:
  - Optimized `serial()` method in `Bang.cpp` for faster response times.
  - Reduced `arduino_exec.py` startup time by streamlining Serial setup.
- **Documentation**:
  - Expanded wiki with detailed guides (e.g., `DynamicUploading.md`, `PythonAgent.md`).

## Notes
- **Versioning**: Inferred from commit history, as explicit tags may not exist.
- **Future Plans**: File-based macro storage (e.g., `macros.json`) planned. Check [GitHub Issues](https://github.com/ripred/Bang/issues).
- **Contributions**: Welcome to enhance changelog (see [Contributing](Contributing.md)).

## Next Steps
- Explore [FAQ](FAQ.md) for common questions.
- Check [Contributing](Contributing.md) for adding updates.
- See [Code Structure](CodeStructure.md) for file details.

---
[Back to Home](Home.md)