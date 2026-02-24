# Contributing to MDT

Thank you for your interest in contributing to the MDT (Mobile Device Testing) module.

## Getting Started

1. Fork the repository
2. Clone your fork locally
3. Create a feature branch from `main`

## Module Structure

MDT follows the [BMAD module specification](https://github.com/bmad-method/bmad-method). All contributions must conform to this structure:

```
mdt-module/
├── module.yaml          # Module manifest and configuration
├── module-help.csv      # Help entries for BMAD help system
├── agents/              # Agent definitions
├── workflows/           # Workflow definitions (steps-c/ pattern)
├── tasks/               # Reusable task specifications
├── docs/                # User documentation
└── templates/           # Report and output templates
```

## Development Guidelines

### Workflows
- Follow the BMAD V6 workflow specification
- Use `steps-c/` directories for conversational step files
- Include `data/` directories for reference data used by steps
- Validate with `bmad:bmb:workflows:validate-workflow`

### Agents
- Follow the BMAD agent specification
- Include sidecar directories for persistent memory when needed
- Validate with `bmad:bmb:agents:validate-agent`

### Tasks
- Use `.spec.md` extension for task specifications
- Keep tasks focused and reusable across workflows

## Pull Request Process

1. Ensure your changes follow the module structure
2. Update documentation if adding new workflows or agents
3. Update CHANGELOG.md with your changes
4. Update TODO.md if completing planned items
5. Submit a PR with a clear description of changes

## Code of Conduct

Be respectful and constructive. We're all here to build better tools.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
