# Contributing

Love the idea of making [Bang](https://github.com/ripred/Bang) even more epic? Welcome to the crew! This open-source project thrives on contributions to boost its `!` (shell), `&` (sketch uploads), and `@` (macro) command powers, keeping your Arduino lean and mean. Whether it’s code, docs, or tests, your ideas can make Bang the ultimate command-line beast. Let’s team up and take this microcontroller magic to the next level!

## Ways to Contribute
- **Code**: Add features, optimize performance, or fix bugs in `Bang.h`, `Bang.cpp`, or `arduino_exec.py`.
- **Documentation**: Enhance this wiki, clarify guides, or add examples.
- **Testing**: Write tests for `!`, `&`, or `@` commands (see [Testing](Testing.md)).
- **Bug Reports**: Report issues with clear steps to reproduce.
- **Feature Requests**: Suggest new tricks like file-based macro storage.
- **Examples**: Create sketches for `examples/` showcasing Bang’s power.

## Getting Started
1. **Explore the Project**:
   - Review [Code Structure](CodeStructure.md) for file roles.
   - Check [Installation](Installation.md) and [Usage](Usage.md) to set up Bang.
2. **Check Issues**:
   - Visit [GitHub Issues](https://github.com/ripred/Bang/issues) for tasks or to report bugs.
   - Look for “good first issue” tags for beginner-friendly tasks.
3. **Fork the Repository**:
   - Fork on GitHub.
   - Clone your fork:
    
    ```bash
    git clone https://github.com/your-username/Bang.git
    ```

## Contribution Guidelines

### Code Contributions
- **Coding Standards**:
  - Use C++ for `Bang.h`/`Bang.cpp`, Python for `arduino_exec.py`.
  - Keep memory low for Arduino (e.g., use `BANG_P` for static strings).
  - Add comments for clarity.
- **File Structure**:
  - Add Arduino code to `Bang.h`/`Bang.cpp` or `examples/`.
  - Update `arduino_exec.py` for host-side changes.
- **Testing**:
  - Add tests in new sketches or modify `arduino_exec.py` for validation.
  - Test with `BANG("@list_macros")`, `!echo`, and `&blink\n`.
- **Pull Requests**:
  - Create a branch: `git checkout -b feature/your-feature`.
  - Commit with clear messages (e.g., “Add @macro file storage”).
  - Push and submit a PR to the main repository.
  - Describe changes, link issues (e.g., “Fixes #10”).
- **Review Process**: PRs are checked for functionality, memory efficiency, and safety.

### Documentation Contributions
- **Wiki Updates**: Edit Markdown files (e.g., `Usage.md`) or add new ones.
- **Examples**: Add sketches to `examples/` with wiki notes.
- **Submitting**:
  - Propose changes via PRs, editing wiki files.
  - Describe purpose (e.g., “Clarify macro setup in PythonAgent.md”).

### Bug Reports
- Use [GitHub Issues](https://github.com/ripred/Bang/issues).
- Include:
  - Title (e.g., “@play macro fails”).
  - Steps to reproduce (e.g., “Run `BANG(\"@play\")` after `sudo`”).
  - Expected vs. actual behavior.
  - Arduino model, OS, and setup (e.g., Uno, Windows, COM3).
- Check for duplicates.

### Feature Requests
- Submit via GitHub Issues, tagged “enhancement”.
- Describe feature (e.g., “File-based macro storage in macros.json”).
- Explain benefits and challenges.

## Development Environment
- **Tools**: Arduino IDE, Python 3, `pyserial`, `arduino-cli`, Git.
- **Setup**: See [Installation](Installation.md).
- **Constraints**: Keep sketches ≤ 32K flash, minimize RAM for Arduino.

## Community Guidelines
- Be respectful and collaborative.
- Follow the [MIT License](License.md).
- Credit others’ work when building on it.

## Example Contribution
To fix a macro bug:
1. Fork and branch: `git checkout -b fix/macro`.
2. Edit `arduino_exec.py` for safer `@add_macro` parsing.
3. Add test sketch in `examples/test_macro.ino`.
4. Submit PR: “Fix macro parsing, closes #15.”

## Next Steps
- Check [License](License.md) for legal terms.
- Explore [Testing](Testing.md) for test strategies.
- See [FAQ](FAQ.md) for contribution questions.

---
[Back to Home](Home.md) | [Next: License](License.md)