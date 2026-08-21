# Contributing

We welcome contributions to Noctis-Hypr! This project is built for the community and thrives on user feedback and improvements.

## How to Contribute

### Reporting Issues

If you find a bug or have a feature request:

1. Check if the issue has already been reported in the [GitHub Issues](https://github.com/T-Crypt/Noctis-Hypr/issues)
2. Create a new issue with a clear description of the problem
3. Include steps to reproduce (if it's a bug)
4. Add your system information (Arch Linux version, Hyprland version)

### Submitting Pull Requests

1. Fork the repository
2. Create a feature branch from `main`
3. Make your changes following the project's coding conventions
4. Write clear commit messages
5. Submit a pull request with a detailed description of your changes

## Code Style Guidelines

### PowerShell Scripts (if any)

- Use 2-space indentation
- Follow approved verb-noun naming for functions (Get-, Set-, New-, etc.)
- Comments should explain *why*, not *what*
- Add synopsis/parameter blocks on any script meant to be reused

### Bash Scripts

- Follow the existing code style in the project
- Use descriptive variable names
- Include proper error handling with `set -euo pipefail`
- Document complex logic with comments

### Documentation

- Keep documentation clear and concise
- Update relevant wiki pages when changing functionality
- Examples should be runnable and correct

## Development Workflow

1. **Clone the repository**:
   ```bash
   git clone https://github.com/T-Crypt/Noctis-Hypr.git
   cd Noctis-Hypr
   ```

2. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**:
   - Update code or documentation as needed
   - Test your changes thoroughly

4. **Submit a pull request**:
   - Describe what your changes do
   - Reference any related issues
   - Include before/after examples if applicable

## Testing

Before submitting a pull request, make sure to:

1. Test installation with different profile/layer combinations
2. Verify that existing functionality still works
3. Check that the `--dry-run` flag works correctly
4. Ensure backups and uninstallation work as expected

## License

By contributing to Noctis-Hypr, you agree that your contributions will be licensed under the same license as the project (typically MIT or similar).

## Community Guidelines

- Be respectful and constructive in all interactions
- Follow the project's code of conduct
- Help others who are new to the project
- Keep discussions focused on improving the software

## Code of Conduct

We pledge to create a welcoming and inclusive environment for all contributors. We expect all participants to:

- Be respectful and considerate
- Listen actively to others' viewpoints  
- Avoid personal attacks or derogatory comments
- Focus on constructive feedback
- Support new contributors

## Questions?

If you have questions about contributing, feel free to open an issue or reach out through the GitHub repository. We're happy to help newcomers get started!