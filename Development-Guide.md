# Development Guide

This guide is for developers who want to contribute to or extend Noctis-Hypr.

## Getting Started with Development

### Setting up the Development Environment

To work on Noctis-Hypr:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/T-Crypt/Noctis-Hypr.git
   cd Noctis-Hypr
   ```

2. **Understand the structure**:
   ```
   Noctis-Hypr/
   ├── install.sh / uninstall.sh     # Main orchestrators
   ├── noctis.toml.example           # Configuration template
   ├── lib/                          # Core libraries
   │   ├── install/                  # Installation logic
   │   └── toml/                     # TOML parsing and merging
   ├── profiles/                     # Package definitions
   │   ├── base/                     # Base profiles
   │   └── layers/                   # Optional layers  
   ├── themes/                       # Theme presets
   ├── Configs/                      # Configuration files
   │   ├── quickshell/noctis/        # Quickshell components
   │   ├── hypr/                     # Hyprland configuration
   │   └── .local/                   # Local binaries
   └── scripts/                      # Utility scripts
   ```

3. **Test your changes**:
   - Always run `./install.sh --dry-run` first to verify changes
   - Test with different profile/layer combinations
   - Verify backups work correctly

### Development Best Practices

1. **Follow existing patterns**: Match the code style and conventions used in the project
2. **Write clear commit messages**: Explain what changed and why
3. **Document changes**: Update relevant documentation when making modifications  
4. **Test thoroughly**: Ensure changes don't break existing functionality
5. **Keep commits focused**: Each commit should address a single issue or feature

## Contributing Code

### How to Submit Changes

1. **Fork the repository** on GitHub
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** following project conventions
4. **Write tests** if applicable (even simple manual tests are helpful)
5. **Update documentation** for new features or changes
6. **Submit a pull request** with detailed description

### Code Style Guidelines

#### Bash Scripts
- Use 2-space indentation
- Follow the existing code style in the project  
- Include proper error handling with `set -euo pipefail`
- Document complex logic with comments
- Use descriptive variable names

#### Lua Configuration
- Follow Hyprland configuration conventions
- Maintain consistent formatting
- Comment complex configurations
- Use meaningful variable names

#### Python Scripts (if any)
- Follow PEP 8 style guide
- Include docstrings for functions
- Handle errors gracefully
- Keep functions focused and reusable

### Testing Your Changes

1. **Dry-run testing**:
   ```bash
   ./install.sh --dry-run --profile minimal
   ```

2. **Profile testing**:
   ```bash
   ./install.sh --profile full --with gaming,dev
   ```

3. **Backup verification**:
   - Ensure backups are created properly
   - Test uninstall restoration

4. **Integration testing**:
   - Test all keybinding combinations
   - Verify theme switching works correctly
   - Check Quickshell components function properly

## Understanding the Codebase

### Installation Process Flow

The main installation process follows this flow:

1. **Initialization**: Load configuration and set up environment
2. **Detection**: Identify system requirements and AUR helper  
3. **Backup**: Create timestamped backup of current configs
4. **Resolution**: Merge profiles and layers into package list
5. **Validation**: Verify package list and system compatibility
6. **Installation**: Install packages using AUR helper
7. **Configuration**: Copy configuration files to `~/.config/`
8. **Finalization**: Update `noctis.toml` with resolved configuration

### Configuration Resolution Logic

The TOML merging logic:
- Base profile loaded from `profiles/base/<profile>.toml`
- Selected layers merged from `profiles/layers/<layer>.toml`
- Custom apps from `profiles/custom_apps.lst` included
- Packages deduplicated across all sources
- Final resolution validated before installation

### Quickshell Integration Points

Key integration points:
- `Configs/quickshell/noctis/config/` - Configuration singletons  
- `Configs/quickshell/noctis/services/` - System service integrations
- `Configs/quickshell/noctis/components/` - UI primitive components
- `Configs/quickshell/noctis/modules/` - Individual modules (bar, launcher, etc.)

## Adding New Features

### Creating New Profiles

To add a new profile:
1. Create `profiles/base/newprofile.toml`
2. Define the package list in the appropriate format
3. Test with installation
4. Update documentation

### Creating New Layers

To add a new layer:
1. Create `profiles/layers/newlayer.toml`  
2. Define packages and any metadata
3. Test combination with existing profiles
4. Update documentation

### Extending the CLI

To add new `noctis` commands:
1. Add command logic in `scripts/`
2. Register command in main CLI handler
3. Add appropriate documentation
4. Test command functionality

### Adding New Themes

To create a new theme:
1. Create directory in `themes/`
2. Add wallpaper files
3. Configure color generation settings  
4. Test with theme switching
5. Update documentation

## Debugging and Troubleshooting

### Common Development Issues

1. **Installation failures**:
   - Check `install.log` for error details
   - Run `--dry-run` to preview actions
   - Verify system dependencies are installed

2. **Configuration issues**:
   - Validate TOML syntax
   - Test with minimal profile first
   - Check file permissions

3. **Theme problems**:  
   - Ensure wallust is working properly
   - Verify wallpaper paths are correct
   - Test theme switching manually

### Debugging Tools

Useful debugging approaches:
- `set -x` for shell script tracing
- `echo` statements for flow control
- Manual execution of individual steps
- `--dry-run` flag for safe testing
- Log analysis in `install.log`

## Performance Optimization

### Code Optimization Techniques

1. **Efficient algorithms**: Use appropriate data structures for merging
2. **Parallel processing**: Where possible, run independent operations concurrently  
3. **Memory management**: Avoid unnecessary variable creation
4. **Caching**: Cache expensive operations where beneficial
5. **Minimal dependencies**: Reduce external dependencies where possible

### Installation Optimization

Optimization strategies:
- Batch package installations when possible
- Use efficient backup methods
- Pre-resolve configurations to reduce runtime overhead
- Minimize system calls during operations

## Documentation Guidelines

### Updating Documentation

When making code changes, ensure documentation is updated:

1. **Wiki Pages**: Update relevant wiki pages with new features
2. **Code Comments**: Add inline comments for complex logic
3. **README Updates**: Update main README if necessary
4. **Example Usage**: Include example usage where appropriate

### Documentation Style

- Use consistent terminology throughout
- Include clear examples and command usage
- Document edge cases and limitations  
- Keep documentation up-to-date with code changes
- Use markdown format consistently

## Release Process

### Preparing a Release

Before making a release:

1. **Update changelog**: Document all changes
2. **Test thoroughly**: Ensure no regressions
3. **Update version numbers**: In relevant files
4. **Verify installation**: Test with different configurations  
5. **Update documentation**: Ensure all docs are current
6. **Create release notes**: Comprehensive summary of changes

### Versioning Strategy

Noctis-Hypr uses semantic versioning:
- **Major versions**: Breaking changes or major feature additions
- **Minor versions**: New features and improvements  
- **Patch versions**: Bug fixes and small improvements

## Community Guidelines for Contributors

### Code Review Process

All contributions go through code review:
1. Submit pull request with clear description
2. Address feedback from reviewers  
3. Ensure tests pass
4. Merge after approval

### Community Standards

- Be respectful in all interactions
- Help new contributors get started
- Focus on constructive feedback
- Support the project's goals and vision

## Future Development Roadmap

### Planned Enhancements

1. **Enhanced AI Integration**: Deeper workflows and tooling integration  
2. **Improved Gaming Profile**: Performance modes and Proton polish
3. **Better Theme Architecture**: Directory-per-theme wallpaper sets
4. **Settings CLI**: Real `noctis doctor` drift check and GTK4 welcome window
5. **Maintenance Tooling**: Versioning, migrations, and CI integration

### Development Priorities

1. **Stability improvements**: Bug fixes and stability enhancements  
2. **Performance optimization**: Faster installations and better resource usage
3. **Feature expansion**: New capabilities based on community feedback
4. **Documentation**: Continued improvement of documentation quality

This development guide provides the foundation for contributing to Noctis-Hypr and understanding how to extend its functionality while maintaining code quality and system stability.