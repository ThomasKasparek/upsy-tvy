# Contributing to Upsy-Tvy

Thank you for considering contributing to Upsy-Tvy! This document provides guidelines for contributing to the project.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- **Clear title and description**
- **Steps to reproduce** the behavior
- **Expected behavior**
- **Actual behavior**
- **ESPHome version** you're using
- **Hardware details** (ESP32 model, Vevor lift model)
- **Configuration files** (sanitize secrets!)
- **Log output** (set Debug Level to DEBUG)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, include:

- **Clear title and description**
- **Use case** - why would this be useful?
- **Proposed solution** (if you have one)
- **Alternative solutions** you've considered
- **Examples** from other projects

### Pull Requests

1. **Fork the repository** and create your branch from `main`
2. **Follow the code style** (YAML indentation, comments)
3. **Test your changes** thoroughly on real hardware if possible
4. **Update documentation** (README, comments, CHANGELOG)
5. **Write clear commit messages**
6. **Submit the pull request**

## Code Style Guidelines

### YAML Style

- Use 2 spaces for indentation
- Add comments for complex logic
- Group related items together
- Use descriptive names for IDs and entities

### Comments

- Document protocol details
- Explain calibration formulas
- Note hardware-specific requirements
- Include examples where helpful

### Commit Messages

- Use present tense ("Add feature" not "Added feature")
- Start with a capital letter
- Keep first line under 72 characters
- Reference issues and pull requests

Example:
```
Add target height slider feature

- Implement slider for setting target height
- Add automatic movement to target
- Update documentation

Closes #123
```

## Testing

Before submitting changes:

1. **Validate YAML** syntax with ESPHome
2. **Test on real hardware** if possible
3. **Check all buttons** and controls work
4. **Verify height readings** are accurate
5. **Test edge cases** (min/max limits, unit switching)

## Development Setup

1. **Clone the repository**
```bash
git clone https://github.com/ThomasKasparek/upsy-tvy.git
cd upsy-tvy
```

2. **Create a test configuration**
```bash
cp example.yaml my-test.yaml
# Edit my-test.yaml with your settings
```

3. **Validate configuration**
```bash
esphome config my-test.yaml
```

4. **Test on hardware**
```bash
esphome run my-test.yaml
```

## Project Structure

```
upsy-tvy/
├── README.md                  # Main documentation
├── LICENSE                    # MIT license
├── CHANGELOG.md              # Version history
├── CONTRIBUTING.md           # This file
├── .gitignore                # Git ignore rules
├── vevor-tv-lift.yaml        # Main package file
├── example.yaml              # Example configuration
└── secrets.yaml.example      # Secrets template
```

## Release Process

1. Update `CHANGELOG.md` with new version
2. Tag the release: `git tag v1.x.x`
3. Push tags: `git push --tags`
4. Create GitHub release with notes
5. Announce in discussions

## Questions?

- **Issues:** For bugs and feature requests
- **Discussions:** For questions and general discussion
- **Pull Requests:** For code contributions

Thank you for contributing! 🎉
