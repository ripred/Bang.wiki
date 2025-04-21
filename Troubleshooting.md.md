# Troubleshooting

Got a snag while making your Arduino a command-line champ with [Bang](https://github.com/ripred/Bang)? No sweat! This page tackles common issues when using `!` (shell), `&` (sketch uploads), and `@` (macro) commands, ensuring your `BANG("echo Hello")` or `BANG("&blink\n")` runs smoothly. From serial hiccups to macro mix-ups, we’ve got fixes to keep your Arduino lean and mean. Let’s squash those bugs and get back to dominating the host!

## Common Issues and Fixes

### 1. Serial Monitor Shows No Output
- **Symptoms**: Blank Serial Monitor after uploading a sketch (e.g., `blink.ino`).
- **Causes**:
  - Wrong baud rate or port.
  - `arduino_exec.py` not running.
  - Serial not initialized.
- **Fixes**:
  - Set Serial Monitor to 38400 baud (**Tools > Serial Monitor**).
  - Verify port (**Tools > Port**, e.g., `/dev/cu.usbserial-00100` on macOS/Linux, `COM3` on Windows).
  - Ensure `arduino_exec.py` is running:
    - **macOS/Linux**:
      
        ```bash
        sudo python3 arduino_exec.py -p /dev/cu.usbserial-00100 -b 38400
        ```
      
    - **Windows**:
      
        ```bash
        python arduino_exec.py -p COM3 -b 38400
        ```
      
      Run Command Prompt or PowerShell as administrator: Right-click, select “Run as administrator”.
  - Check sketch for `Serial.begin(38400)` and `while (!Serial) ;`:
    
    ```cpp
    void setup() {
        Serial.begin(38400);
        while (!Serial) ;
    }
    ```

### 2. Macro Command Fails
- **Symptoms**: `BANG("@play")` does nothing or shows “unrecognized macro command”.
- **Causes**:
  - Macro not defined in `macros` dictionary.
  - Syntax error in `@add_macro`.
- **Fixes**:
  - List macros: `BANG("@list_macros")` to check defined macros.
  - Define macro correctly:
    
    ```cpp
    BANG("@add_macro:play:osascript -e 'tell application \"Music\" to play'");
    ```
    
  - Verify in Serial Monitor (should show `Macro 'play' created`).
  - Restart `arduino_exec.py` if macros reset:
    - **macOS/Linux**:
      
        ```bash
        sudo python3 arduino_exec.py -p /dev/cu.usbserial-00100 -b 38400
        ```
      
    - **Windows**:
      
        ```bash
        python arduino_exec.py -p COM3 -b 38400
        ```
      
      Run as administrator.
  - See [Python Agent](PythonAgent.md) for macro setup.

### 3. Sketch Upload Fails
- **Symptoms**: `BANG("&blink\n")` doesn’t upload, Serial Monitor shows errors (e.g., “Invalid sketch path”).
- **Causes**:
  - `arduino-cli` not installed/configured.
  - Sketch file (e.g., `blink.ino`) not found.
  - Incorrect serial port or permissions.
- **Fixes**:
  - Verify `arduino-cli`:
    
    ```bash
    arduino-cli version
    arduino-cli core update-index
    arduino-cli core install arduino:avr
    ```
    
  - Ensure sketch file is in `arduino_exec.py`’s directory (e.g., `blink.ino`).
  - Check port and privileges:
    - **macOS/Linux**:
      
        ```bash
        sudo python3 arduino_exec.py -p /dev/cu.usbserial-00100 -b 38400
        ```
      
    - **Windows**:
      
        ```bash
        python arduino_exec.py -p COM3 -b 38400
        ```
      
      Run as administrator.
  - Test with a simple sketch first.
  - See [Dynamic Uploading](DynamicUploading.md) for details.

### 4. Privileged Commands Fail
- **Symptoms**: `BANG("reboot")` or `BANG("@reboot")` fails with permission errors.
- **Causes**: `arduino_exec.py` not running with elevated privileges.
- **Fixes**:
  - Run with elevated privileges:
    - **macOS/Linux**:
      
        ```bash
        sudo python3 arduino_exec.py -p /dev/cu.usbserial-00100 -b 38400
        ```
      
    - **Windows**:
      
        ```bash
        python arduino_exec.py -p COM3 -b 38400
        ```
      
      Run Command Prompt or PowerShell as administrator.
  - Define macro correctly:
    
    ```cpp
    BANG("@add_macro:reboot:reboot");
    BANG("@reboot");
    ```
    
  - Check Serial Monitor for error messages.

### 5. Incorrect Command Output
- **Symptoms**: `BANG("echo Hello")` returns unexpected results.
- **Causes**:
  - Syntax error in command.
  - Host shell misinterpreting command.
- **Fixes**:
  - Verify command syntax:
    
    ```cpp
    BANG("echo Hello World"); // Correct
    BANG("ECHO hello"); // Incorrect
    ```
    
  - Test in host terminal first (e.g., `echo Hello World`).
  - Add logging in `arduino_exec.py`:
    
    ```python
    print(f"Executing: {command}")
    result = execute_command(command)
    print(f"Result: {result}")
    ```

### 6. Arduino Doesn’t Restart After Upload
- **Symptoms**: `BANG("&blink\n")` runs but Arduino doesn’t restart with new sketch.
- **Causes**: `arduino-cli` upload failed or wrong port.
- **Fixes**:
  - Check `arduino_exec.py` logs for `arduino-cli` errors.
  - Verify port in `arduino_exec.py` matches Arduino’s port.
  - Ensure elevated privileges:
    - **macOS/Linux**:
      
        ```bash
        sudo python3 arduino_exec.py -p /dev/cu.usbserial-00100 -b 38400
        ```
      
    - **Windows**:
      
        ```bash
        python arduino_exec.py -p COM3 -b 38400
        ```
      
      Run as administrator.
  - Test upload manually:
    
    ```bash
    arduino-cli upload -p /dev/cu.usbserial-00100 --fqbn arduino:avr:uno blink.ino
    ```

## Debugging Tips
- **Log Commands**: Add `Serial.println()` in sketches to trace commands:
    
    ```cpp
    BANG("echo Hello");
    Serial.println("Sent echo command");
    ```
    
- **Verbose Agent**: Modify `arduino_exec.py` for detailed logs:
    
    ```python
    print(f"Received: {line}")
    ```
    
- **Check Macros**: Use `BANG("@list_macros")` to verify macro state.
- **Test Serial**: Use a simple sketch to confirm Serial-USB:
    
    ```cpp
    void setup() {
        Serial.begin(38400);
    }
    void loop() {
        Serial.println("Test");
        delay(1000);
    }
    ```

## Next Steps
- Explore [Examples](Examples.md) for working sketches.
- Check [Python Agent](PythonAgent.md) for `arduino_exec.py` customization.
- See [FAQ](FAQ.md) for more solutions.

---
[Back to Home](Home.md) | [Next: Options](Options.md)