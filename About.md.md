# About Bang

[Bang](https://github.com/ripred/Bang) is a straight-up game-changer for Arduino, letting your microcontroller take charge of a PC, Mac, or Linux host via Serial-USB like a boss! With Bang, your Arduino can fire off shell commands, trigger custom macros, and even reprogram itself with new sketches, blowing past the 32K flash limit to create apps as big as your wildest dreams—each uploaded sketch just needs to fit in 32K. Whether you’re dropping `BANG("echo Hello")` for a quick shell command, `BANG("@play")` for a slick macro, or `BANG("&blink\n")` to swap in a new sketch, Bang unlocks the host’s full power for storage, internet, and more. This wiki dives into why Bang rocks and who it’s for, all while keeping it lean for Arduino’s tight memory constraints.

## Purpose and Goals
Bang’s mission is to make your Arduino the ultimate command center, with goals to:
- **Unleash Host Power**: Execute shell commands (`!echo Hello`) or custom macros (`@play`) to tap into the host’s disk, internet, or apps like music players.
- **Break the Flash Barrier**: Enable self-reprogramming with `&sketch_name\n` (e.g., `&blink\n`), letting apps scale infinitely by swapping 32K subsystems—if the new sketch has Bang, it keeps the party going!
- **Simplify with Macros**: Offer `BANG`, `BANG_P`, and `BANG_S` macros to fire commands like `BANG("curl https://example.com")` or `BANG("@reboot")` with minimal code.
- **Stay Arduino-Friendly**: Run in minimal RAM, optimized for boards like Uno or Nano, no extra hardware needed beyond a USB cable.
- **Inspire Creativity**: Provide a hackable, open-source platform for IoT gadgets, self-evolving sketches, or wild projects—the possibilities are endless! 😃

## Technical Scope
- **Platform**: Arduino (e.g., Uno, Nano) with Serial-USB, no extra hardware (optional FTDI module for dual streams).
- **Communication**: Serial at 38400 baud (configurable), using `!` for shell commands, `&` for sketch uploads, and `@` for user-defined macros.
- **Core Components**:
  - **Arduino Library**: `Bang.h` and `Bang.cpp` provide the `Bang` class and macros (`BANG`, `BANG_P`, `BANG_S`) for commands like `BANG("echo Hello")` or `BANG("@play")`.
  - **Python Agent**: `arduino_exec.py` runs on the host, handling `!`, `&`, and `@` commands, with `sudo` for privileged actions (e.g., `!reboot`, `@reboot`).
  - **Dynamic Reprogramming**: Uploads via `&blink\n` use `arduino-cli`, enabling unlimited app size (each sketch ≤ 32K).
- **Macro Setup**: Define `@macro_name` in `arduino_exec.py` (e.g., map `@play` to `osascript -e 'tell application \"Music\" to play'`), making complex commands a snap.
- **License**: MIT License, copyrighted by Trent M. Wyatt (see [License](License.md)).

## Target Audience
- **Arduino Hobbyists**: Folks building smart projects needing host power (e.g., storage, internet).
- **IoT Developers**: Coders controlling devices like Hue lights or fetching weather via `BANG("curl ...")`.
- **Hackers and Makers**: Devs creating self-updating sketches with `BANG("&blink\n")` or custom macros like `@play`.
- **Educators and Students**: Learners exploring Serial communication, host-Arduino integration, or dynamic code.
- **Creative Coders**: Anyone dreaming up wild apps, from music players to self-evolving systems.

## Why Bang?
Bang’s a total badass, blending Arduino’s simplicity with the host’s muscle. It’s not just about running `!date` or `@play`—it’s about rewriting your Arduino on the fly with `&sketch_name\n`, making apps that grow without limits. Open-source, hackable, and packed with macros, Bang’s your ticket to epic projects. The heavy lifting’s done—go build something crazy!

## Next Steps
- Follow [Installation](Installation.md) to get Bang up and running.
- Check [Usage](Usage.md) to start firing `BANG("echo Hello")`, `BANG("@play")`, or `BANG("&blink\n")`.
- Dive into [Dynamic Uploading](DynamicUploading.md) to master self-reprogramming.

---
[Back to Home](Home.md) | [Next: Installation](Installation.md)