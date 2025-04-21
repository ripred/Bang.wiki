# Bang Class

The [Bang](https://github.com/ripred/Bang) library’s `Bang` class is your Arduino’s secret weapon, letting you fire off shell commands (`!`), upload sketches (`&`), and manage slick user-defined macros (`@`) like a pro! Packed into `Bang.h` and `Bang.cpp`, this class handles Serial-USB communication with a host, keeping things lean for Arduino’s tight memory. With macros like `BANG("@add_macro:play:osascript ...")` to define macros or `BANG("&blink\n")` to reprogram, `Bang` makes your microcontroller a command-line beast. Let’s break down its power!

## Overview
- **Purpose**: Sends commands (`!`, `&`, `@`) to the host and reads responses via Serial-USB.
- **Files**:
  - `Bang.h`: Defines the `Bang` class and `BANG`, `BANG_P`, `BANG_S` macros.
  - `Bang.cpp`: Implements command sending and response handling.
- **Key Features**:
  - Send shell commands (e.g., `BANG("echo Hello")` sends `!echo Hello`).
  - Upload sketches (e.g., `BANG("&blink\n")` uploads `blink.ino`).
  - Manage macros dynamically (e.g., `BANG("@add_macro:play:osascript ...")`, `BANG("@play")`, `BANG("@delete_macro:play")`).

## Class Structure

### Constructors
- **Single Stream**:
    
    ```cpp
    Bang(Stream &stream); // Commands and output via one stream (e.g., Serial)
    ```
    
- **Dual Streams**:
    
    ```cpp
    Bang(Stream &cmd, Stream &out); // Commands via cmd (e.g., SoftwareSerial), output via out (e.g., Serial)
    ```
    
- **Example**:
    
    ```cpp
    #include <Bang.h>
    Bang bang(Serial); // Single Serial stream
    ```
    
    Or with FTDI module:
    
    ```cpp
    #include <SoftwareSerial.h>
    SoftwareSerial cmd_serial(10, 11); // RX, TX
    Bang bang(cmd_serial, Serial);
    ```

### Methods
- **serial(const char *cmd)**: Sends a command (e.g., `!echo Hello`, `@play`, `&blink\n`).
    
    ```cpp
    bang.serial("echo Hello"); // Sends !echo Hello
    ```
    
- **serial(const __FlashStringHelper *cmd)**: Sends from PROGMEM.
    
    ```cpp
    bang.serial(FPSTR("date")); // Sends !date
    ```
    
- **serial(String &cmd)**: Sends a `String`.
    
    ```cpp
    String cmd = "@play";
    bang.serial(cmd); // Sends @play
    ```

### Macros
- **BANG(cmd)**: Sends a string literal.
    
    ```cpp
    BANG("echo Hello"); // Sends !echo Hello
    BANG("@play"); // Sends @play
    ```
    
- **BANG_P(cmd)**: Sends from PROGMEM.
    
    ```cpp
    BANG_P(PSTR("@weather")); // Sends @weather
    ```
    
- **BANG_S(cmd)**: Sends a `String`.
    
    ```cpp
    String cmd = "&blink\n";
    BANG_S(cmd); // Sends &blink\n
    ```

## Macro Management
The `Bang` class supports dynamic macro management via `@` commands:
- **Invoke Macro**:
    
    ```cpp
    BANG("@play"); // Runs macro (e.g., osascript for music)
    ```
    
- **Define Macro**:
    
    ```cpp
    BANG("@add_macro:play:osascript -e 'tell application \"Music\" to play'"); // Defines @play
    ```
    
- **Delete Macro**:
    
    ```cpp
    BANG("@delete_macro:play"); // Deletes @play
    ```
    
- **List Macros**:
    
    ```cpp
    BANG("@list_macros"); // Returns macro list (e.g., "play": "osascript ...")
    ```
    
- **Host Setup**: Macros are stored in an in-memory dictionary in `arduino_exec.py`, reset on restart. See [Python Agent](PythonAgent.md) for details.

## Usage Example
Combine commands in a sketch:

    ```cpp
    #include <Bang.h>
    Bang bang(Serial);

    void setup() {
        Serial.begin(38400);
        while (!Serial) ;
    }

    void loop() {
        BANG("echo Hello World"); // Shell command
        delay(1000);
        BANG("@add_macro:play:osascript -e 'tell application \"Music\" to play'"); // Define macro
        delay(1000);
        BANG("@play"); // Play music
        delay(5000);
        BANG("@list_macros"); // List macros
        delay(1000);
        BANG("@delete_macro:play"); // Delete macro
        delay(1000);
        BANG("&blink\n"); // Upload blink.ino
        delay(10000);
    }
    ```

## Notes
- **Memory**: Optimized for Arduino’s low RAM, using PROGMEM (`BANG_P`) where possible.
- **Macros**: Stored in-memory in `arduino_exec.py`; future versions may use file-based storage (e.g., `macros.json`).
- **Uploads**: `&sketch_name\n` enables unlimited app size (each sketch ≤ 32K).

## Next Steps
- Dive into [Python Agent](PythonAgent.md) for `arduino_exec.py` and macro setup.
- Explore [Examples](Examples.md) for sketches using `Bang`.
- Check [Dynamic Uploading](DynamicUploading.md) for `&` commands.

---
[Back to Home](Home.md) | [Next: Python Agent](PythonAgent.md)