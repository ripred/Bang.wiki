# Security

When you’re unleashing [Bang](https://github.com/ripred/Bang) to dominate your host with `!` (shell), `&` (sketch uploads), and `@` (macro) commands, security’s a big deal! This page dives into keeping your Arduino and host safe while running `arduino_exec.py` with `sudo` and firing off powerful commands like `BANG("reboot")` or `BANG("@add_macro:reboot:reboot")`. With Bang’s lean design for Arduino’s tight memory, you can stay secure and still be a command-line beast. Let’s lock it down!

## Overview
- **Purpose**: Highlight security considerations for Bang’s host-Arduino interaction.
- **Key Risks**:
  - Running `arduino_exec.py` with `sudo` for privileged commands (e.g., `!reboot`, `@reboot`).
  - Executing arbitrary shell commands (`!`) or macros (`@`).
  - Uploading sketches (`&`) that could include malicious code.
- **Goal**: Ensure safe use of Bang’s powerful features.

## Security Considerations

### 1. Sudo Privileges
- **Why Needed**: Commands like `!reboot`, `!shutdown`, or macros (e.g., `BANG("@add_macro:reboot:reboot")`) require `sudo` for `arduino_exec.py`:
    
    ```bash
    sudo python3 arduino_exec.py -p /dev/cu.usbserial-00100 -b 38400
    ```
    
- **Risk**: `sudo` gives `arduino_exec.py` full system access, so malicious commands (e.g., `!rm -rf /`) could cause damage.
- **Mitigation**:
  - **Sanitize Commands**: Only allow trusted sketches to send `!` or `@` commands.
  - **Limit Sudo Scope**: Run `arduino_exec.py` in a restricted environment (e.g., sandbox or container).
  - **Avoid Untrusted Sketches**: Verify sketch code before uploading.

### 2. Arbitrary Shell Commands (`!`)
- **Risk**: `BANG("!rm -rf /")` or similar could harm the host if `arduino_exec.py` runs with `sudo`.
- **Mitigation**:
  - **Command Whitelisting**: Modify `arduino_exec.py` to allow only safe commands (e.g., `echo`, `date`):
    
    ```python
    safe_commands = ['echo', 'date', 'curl']
    if cmd_id == '!' and command.split()[0] in safe_commands:
        result = execute_command(command)
    else:
        result = "Command not allowed"
    ```
    
  - **User Review**: Audit sketches for dangerous `!` commands.
  - **Logging**: Enable verbose logging in `arduino_exec.py` to track commands.

### 3. User-Defined Macros (`@`)
- **Risk**: Dynamic macros (e.g., `BANG("@add_macro:malicious:rm -rf /")`, `BANG("@malicious")`) could execute harmful commands.
- **Mitigation**:
  - **Validate Macros**: Add checks in `create_macro()` to block unsafe commands:
    
    ```python
    def create_macro(name, cmd, macros):
        if any(dangerous in cmd for dangerous in ['rm', 'format']):
            return "Unsafe macro command"
        macros[name] = cmd
    ```
    
  - **List Macros**: Use `BANG("@list_macros")` to monitor defined macros.
  - **Delete Suspicious Macros**: Use `BANG("@delete_macro:malicious")` to remove risky macros.
  - **Trusted Sources**: Only define macros from verified sketches.

### 4. Sketch Uploads (`&`)
- **Risk**: `BANG("&malicious\n")` could upload a sketch with harmful commands (e.g., `BANG("!rm -rf /")`).
- **Mitigation**:
  - **Verify Sketches**: Inspect sketch files (e.g., `blink.ino`) before placing them in `arduino_exec.py`’s directory.
  - **Restricted Paths**: Configure `arduino_exec.py` to only upload from a trusted directory:
    
    ```python
    def compile_and_upload(sketch):
        if not sketch.endswith('.ino') or not os.path.exists(f"/trusted/sketches/{sketch}"):
            return "Invalid sketch path"
        # Run arduino-cli
    ```
    
  - **Test Uploads**: Start with safe sketches like `blink.ino`.

### 5. Serial Communication
- **Risk**: Unsecured Serial-USB could allow unauthorized devices to send commands.
- **Mitigation**:
  - **Secure Port**: Ensure `arduino_exec.py` connects to the correct port (e.g., `/dev/cu.usbserial-00100`).
  - **Authentication**: Add a handshake protocol in sketches (e.g., send a unique ID before commands).
  - **Disconnect When Idle**: Stop `arduino_exec.py` when not in use.

## Best Practices
- **Run Minimal Privileges**: Use `sudo` only when needed (e.g., for `!reboot`, `@reboot`); test without `sudo` for safe commands.
- **Audit Code**: Review sketches and `arduino_exec.py` modifications for security holes.
- **Backup Host**: Protect critical data before running privileged commands.
- **Monitor Macros**: Regularly check `BANG("@list_macros")` to avoid unwanted macros.
- **Update Bang**: Check [GitHub](https://github.com/ripred/Bang) for security patches.

## Troubleshooting
- **Permission Errors**: Ensure `sudo` for `arduino_exec.py` and correct file permissions.
- **Unexpected Behavior**: Log commands in `arduino_exec.py` to trace issues.
- **Macro Issues**: Verify macros with `BANG("@list_macros")`.
- See [Troubleshooting](Troubleshooting.md) for more fixes.

## Next Steps
- Explore [Examples](Examples.md) for safe sketch examples.
- Check [Python Agent](PythonAgent.md) for `arduino_exec.py` customization.
- See [FAQ](FAQ.md) for security questions.

---
[Back to Home](Home.md) | [Next: Troubleshooting](Troubleshooting.md)