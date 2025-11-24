# Versioning Guide

## Semantic Versioning (SemVer)

This project follows [Semantic Versioning 2.0.0](https://semver.org/). Version numbers use the format `MAJOR.MINOR.PATCH`:

```
MAJOR.MINOR.PATCH
  |     |     |
  |     |     +-- Bug fixes, no API changes
  |     +-------- New features, backward compatible
  +-------------- Breaking changes, incompatible API changes
```

### Version Increment Rules

- **MAJOR** (1.0.0 → 2.0.0): Increment when making incompatible API changes
- **MINOR** (1.0.0 → 1.1.0): Increment when adding functionality in a backward-compatible manner
- **PATCH** (1.0.0 → 1.0.1): Increment when making backward-compatible bug fixes

### Examples

```
1.0.0 → 1.0.1   // Fixed a bug
1.0.1 → 1.1.0   // Added new optional parameter
1.1.0 → 2.0.0   // Removed deprecated function
```

## Pre-release Versions

Pre-release versions indicate unstable releases and use hyphenated identifiers:

```
1.0.0-alpha.1    // Early internal testing
1.0.0-beta.1     // Feature-complete, but may have bugs
1.0.0-rc.1       // Release candidate, final testing
1.0.0            // Stable release
```

### Pre-release Naming Convention

- **alpha**: Internal testing, unstable, missing features
- **beta**: Feature-complete, external testing, may have bugs
- **rc** (Release Candidate): Final testing before stable release
- **dev** or **snapshot**: Development builds, not for production

## Build Metadata

Build metadata can be added with a plus sign:

```
1.0.0+20240124
1.0.0-beta.1+exp.sha.5114f85
```

Build metadata does not affect version precedence.

## Breaking Change Policy

### What Constitutes a Breaking Change?

A breaking change is any modification that requires users to change their code. Examples include:

- Removing or renaming public APIs, functions, classes, or methods
- Changing function signatures (parameters, return types)
- Changing behavior of existing functionality
- Removing or renaming configuration options
- Changing data formats or schemas
- Increasing minimum version requirements for dependencies
- Removing deprecated features

### What is NOT a Breaking Change?

- Adding new optional parameters with default values
- Adding new functions, classes, or methods
- Fixing bugs that restore intended behavior
- Performance improvements
- Internal refactoring with no API impact
- Adding deprecation warnings

### Breaking Change Guidelines

1. **Deprecation First**: Deprecated features before removing them
   ```
   v1.5.0: Add deprecation warning
   v1.6.0: Keep deprecated feature with warnings
   v2.0.0: Remove deprecated feature
   ```

2. **Migration Guides**: Provide clear migration documentation for breaking changes

3. **Changelog**: Document all breaking changes prominently in CHANGELOG.md

4. **Version 0.x.x Exception**: Major version zero (0.y.z) is for initial development. Anything may change at any time. The public API should not be considered stable.

## Environment-Specific Versioning

### Development Environment

```
Branch: develop
Version: 1.2.0-dev+$(git rev-parse --short HEAD)
Auto-increment: Patch version on each merge to develop
```

### Staging Environment

```
Branch: staging
Version: 1.2.0-rc.1
Process: Manual release candidate creation
Testing: Full regression and integration testing
```

### Production Environment

```
Branch: main/master
Version: 1.2.0
Process: Tagged releases only
Deployment: Only from tagged commits
```

## Git Workflow Integration

### Branch Strategy

```
main/master     →  Production releases (1.0.0, 1.1.0)
develop         →  Development (1.1.0-dev)
release/1.1.0   →  Release preparation (1.1.0-rc.1)
hotfix/1.0.1    →  Production hotfixes (1.0.1)
feature/*       →  Feature development
```

### Tag Convention

```bash
# Stable release
git tag -a v1.2.0 -m "Release version 1.2.0"

# Pre-release
git tag -a v1.2.0-rc.1 -m "Release candidate 1.2.0-rc.1"

# Push tags
git push origin v1.2.0
```

### Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add user authentication module
fix: resolve memory leak in data processing
docs: update API documentation
style: format code with prettier
refactor: reorganize folder structure
test: add unit tests for payment module
chore: update dependencies

BREAKING CHANGE: remove legacy API endpoint
```

## Version Management Tools

### package.json (Node.js)

```json
{
  "name": "my-project",
  "version": "1.2.3",
  "scripts": {
    "version:patch": "npm version patch",
    "version:minor": "npm version minor",
    "version:major": "npm version major"
  }
}
```

### Python (setup.py / pyproject.toml)

```python
# setup.py
setup(
    name="my-project",
    version="1.2.3",
)
```

### Automated Versioning

Consider using:
- **semantic-release**: Automated semantic versioning
- **standard-version**: Changelog generation and version bumping
- **bump2version**: Python version bumping tool
- **Maven Release Plugin**: Java project versioning

## Common Standards

### Initial Development (0.x.x)

```
0.1.0  →  First working version
0.2.0  →  New features added
0.9.0  →  Feature-complete, preparing for 1.0.0
1.0.0  →  First stable public release
```

### Long-Term Support (LTS)

```
1.0.0 (LTS)     →  Supported for 3 years
2.0.0           →  Current stable
3.0.0 (LTS)     →  Next LTS
```

### Version Support Policy

- **Current**: Latest major version (full support)
- **Maintenance**: Previous major version (security fixes only)
- **End of Life**: Two versions behind (no support)

Example:
```
v3.x.x  →  Current (new features + bug fixes)
v2.x.x  →  Maintenance (critical bugs + security)
v1.x.x  →  End of Life (no support)
```

## Release Checklist

- [ ] All tests pass in CI/CD
- [ ] Version bumped according to SemVer
- [ ] CHANGELOG.md updated
- [ ] Migration guide written (if breaking changes)
- [ ] Documentation updated
- [ ] Git tag created
- [ ] Release notes published
- [ ] Package published to registry
- [ ] Deployment verified in production

## Version Documentation

### CHANGELOG.md Format

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New feature description

### Changed
- Changes in existing functionality

### Deprecated
- Soon-to-be removed features

### Removed
- Removed features

### Fixed
- Bug fixes

### Security
- Security fixes

## [1.2.0] - 2024-01-24

### Added
- User authentication system
- Password reset functionality

### Fixed
- Memory leak in data processing module

## [1.1.0] - 2024-01-10
...
```

## API Versioning

### URL-Based Versioning

```
/api/v1/users
/api/v2/users
```

### Header-Based Versioning

```
Accept: application/vnd.myapp.v1+json
Accept: application/vnd.myapp.v2+json
```

### Recommendation

- Use URL versioning for major breaking changes
- Maintain at least 2 versions simultaneously
- Deprecate old versions with 6-12 month notice

## References

- [Semantic Versioning 2.0.0](https://semver.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Keep a Changelog](https://keepachangelog.com/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Git Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)