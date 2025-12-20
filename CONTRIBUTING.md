# Contributing to Discord Interaction Handler

First off, thanks for considering to contribute! This project is better because of people like you.

## Code of Conduct

Be respectful. Be helpful. No harassment, discrimination, or hostility.

## How Can I Contribute?

### Reporting Bugs

Before submitting a bug report:
- Check the existing issues to avoid duplicates
- Include your Node.js version and discord.js version
- Provide a minimal code example to reproduce the issue
- Describe what you expected vs. what actually happened

**Don't report security vulnerabilities publicly** - email them instead.

### Suggesting Enhancements

Before suggesting a new feature:
- Check if it's already been suggested in issues
- Explain the use case and why it would be useful
- Provide code examples if possible
- Describe the expected behavior

### Pull Requests

1. Fork the repository
2. Create a branch for your feature (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Add tests if applicable
5. Test your code locally
6. Commit with clear messages (`git commit -m 'Add amazing feature'`)
7. Push to your fork
8. Open a Pull Request

## Development Setup

```bash
git clone https://github.com/YOUR-USERNAME/discord-interaction-handler.git
cd discord-interaction-handler
npm install
```

## Code Style

- Use 2-space indentation
- Use `const` by default
- Use meaningful variable names
- Add comments for complex logic
- Run a linter before submitting

## Testing

Include tests for new features:

```bash
npm test
```

## Commit Messages

Write clear commit messages:
- First line: summary (50 chars max)
- Blank line
- Body: explain what and why (not how)

Examples:
```
Add command validation for slash commands

Validate slash command names match Discord requirements.
This prevents invalid command registration.

Fix null error in button handler

Check if interaction exists before processing.
Fixes #123
```

## Recognition

Contributors are recognized in the README's contributors section.

## Questions?

Feel free to open an issue or ask in the Discord.js community server.

Thanks for contributing! ☕
