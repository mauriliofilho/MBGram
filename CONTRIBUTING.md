# Contributing to MBGram

Thank you for your interest in contributing to MBGram! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

By participating in this project, you agree to maintain a respectful and inclusive environment for all contributors.

## How to Contribute

### Reporting Bugs

If you find a bug, please create an issue on GitHub with:
- A clear, descriptive title
- Steps to reproduce the issue
- Expected behavior vs actual behavior
- Device/OS information
- Screenshots if applicable

### Suggesting Enhancements

Enhancement suggestions are welcome! Please create an issue with:
- A clear description of the enhancement
- Use cases and benefits
- Possible implementation approach (if applicable)

### Pull Requests

1. **Fork the repository** and create your branch from `main`
2. **Follow the project structure** and coding style
3. **Write clear commit messages** describing your changes
4. **Test your changes** thoroughly
5. **Update documentation** if needed
6. **Submit a pull request** with a clear description

## Development Setup

See [BUILD.md](BUILD.md) for detailed setup instructions.

Quick start:
```bash
git clone https://github.com/mauriliofilho/MBGram.git
cd MBGram
./gradlew assembleDebug
```

## Coding Standards

### Java Style Guide
- Use 4 spaces for indentation
- Follow standard Java naming conventions:
  - Classes: `PascalCase`
  - Methods/variables: `camelCase`
  - Constants: `UPPER_SNAKE_CASE`
- Keep methods focused and reasonably sized
- Add comments for complex logic

### Android Best Practices
- Follow Android architecture components guidelines
- Use AndroidX libraries
- Implement proper lifecycle management
- Handle configuration changes appropriately
- Optimize for performance and battery life

### Git Commit Messages
- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line

Example:
```
Add iOS-style message bubbles

- Implement rounded corner message bubbles
- Add gradient background support
- Update theme colors

Fixes #123
```

## Project Structure

- `/app` - Main application module
  - `/src/main/java` - Java source code
  - `/src/main/res` - Android resources
- `/docs` - Additional documentation (if any)

## Testing

### Running Tests
```bash
# Run unit tests
./gradlew test

# Run instrumented tests (requires connected device)
./gradlew connectedAndroidTest
```

### Writing Tests
- Write unit tests for business logic
- Write UI tests for critical user flows
- Aim for good test coverage
- Use meaningful test names

## Telegram Integration

When working on Telegram-related features:
- Maintain compatibility with Telegram's API
- Follow Telegram's security and privacy practices
- Document any deviations from official Telegram behavior
- Respect the GPL v2 license requirements

See [TELEGRAM_INTEGRATION.md](TELEGRAM_INTEGRATION.md) for integration details.

## iOS-Style UI Guidelines

The goal is to provide an iOS-style interface on Android:
- Use iOS-style navigation patterns where appropriate
- Implement iOS-style animations and transitions
- Follow iOS design language for UI components
- Ensure usability isn't compromised for aesthetics

## License

By contributing to MBGram, you agree that your contributions will be licensed under the GPL v2 license, consistent with the Telegram source code.

## Questions?

If you have questions about contributing, feel free to:
- Open an issue for discussion
- Check existing issues and pull requests
- Review the documentation

## Recognition

Contributors will be recognized in the project's acknowledgments. Thank you for helping make MBGram better!
