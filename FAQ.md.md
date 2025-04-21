# Frequently Asked Questions (FAQ)

Got questions about unleashing [Bang](https://github.com/ripred/Bang) to make your Arduino a command-line titan? This FAQ tackles common queries about `!` (shell), `&` (sketch uploads), and `@` (macro) commands, ensuring your `BANG("echo Hello")` or `BANG("@play")` rocks. If your question isn’t here, hit up the [GitHub Issues](https://github.com/ripred/Bang/issues) page. Let’s clear the fog and keep your Arduino lean and mean!

## General Questions

### What is Bang?
Bang is an open-source Arduino library that lets your microcontroller run shell commands, upload sketches, and manage macros on a PC, Mac, or Linux host via Serial-USB. With `BANG("!echo Hello")`, `BANG("&blink\n")`, and `BANG("@play")`, it taps the host’s power (e.g., storage, internet) while staying memory-efficient for Arduino.

### Who is Bang for?
Arduino hobbyists, IoT developers, coders building self-reprogramming apps, and anyone wanting to supercharge their microcontroller with host capabilities.

### What hardware is needed?
- Arduino board (e.g., Uno, Nano) with Serial-USB.
- USB cable.
- Optional: FTDI module for dual streams.
- Host: PC, Mac, or Linux with Python 3.

## Setup and Installation

### How do I install Bang?
Follow [Installation](Installation.md):
1. Clone/download the repository.
2. Install Arduino IDE, `pyserial`, `arduino-cli`.
3. Add Bang library to Arduino.
4. Run `arduino_exec.py` with `sudo`:
   
    ```bash
    sudo python3 arduino_exec.py -p /dev/cu.usbserial-00100 -b 38400
    ```

### Why isn’t `arduino_exec.py` running?
- Check Python 3 and `pyserial` (`pip3 install pyserial`).
- Verify port (`/dev/cu.usbserial-00100` or `COM3`) and baud rate (38400).
- Run with `sudo`:
   
    ```bash
    sudo python3 arduino_exec.py -p /dev/cu.usbserial-00100 -b 38400
    ```
- See [Troubleshooting](Troubleshooting.md).

## Usage

### How do I send a shell command?
Use `BANG`:
   
    ```cpp
    BANG("echo Hello World"); // Sends !echo Hello World
    ```
Run `arduino_exec.py` and check Serial Monitor for output.

### How do I manage macros?
- Define: `BANG("@add_macro:play:osascript -e 'tell application \"Music\" to play'")`.
- Invoke: `BANG("@play")`.
- List: `BANG("@list_macros")`.
- Delete: `BANG("@delete_macro:play")`.
Macros are in-memory, reset on `arduino_exec.py` restart.

### How does dynamic uploading work?
`BANG("&blink\n")` uploads `blink.ino`, replacing the current sketch. Each sketch must be ≤ 32K flash, but apps can grow unlimited by chaining uploads. Ensure `arduino-cli` is set up (see [Dynamic Uploading](DynamicUploading.md)).

### Why doesn’t my `@macro` work?
- Check if defined: `BANG("@list_macros")`.
- Verify syntax: `BANG("@add_macro:name:command")`.
- Ensure `arduino_exec.py` runs with `sudo` for privileged macros (e.g., `@reboot`).
- See [Python Agent](PythonAgent.md).

## Technical Questions

### How does Bang stay memory-efficient?
- Uses `BANG_P` for PROGMEM, minimizing RAM.
- Lean `Bang` class design for Arduino’s constraints.
- In-memory `macros` dictionary avoids file I/O.

### Can I run any shell command?
Yes, but use `sudo` for privileged commands (e.g., `!reboot`). Sanitize commands to avoid risks (see [Security](Security.md)).

### Is there file-based macro storage?
Not yet; macros are in-memory, reset on `arduino_exec.py` restart. Future versions may add `macros.json` storage.

### Do I need an FTDI module?
No, single Serial stream works. Use FTDI for dual streams (command/output separation).

## Contributing

### How can I contribute?
- Submit code, docs, or tests via PRs.
- Report bugs or suggest features on [GitHub Issues](https://github.com/ripred/Bang/issues).
- See [Contributing](Contributing.md).

### Can I add new features?
Yes! Propose via GitHub Issues (e.g., file-based macros). Ensure features fit Arduino’s 32K flash and low RAM.

## Next Steps
- Check [Changelog](Changelog.md) for version history.
- Explore [Contributing](Contributing.md) to join the project.
- See [Code Structure](CodeStructure.md) for file details.

---
[Back to Home](Home.md) | [Next: Changelog](Changelog.md)