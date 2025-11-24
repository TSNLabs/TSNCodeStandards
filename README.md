# TSN Coding Standards

This repository contains comprehensive coding standards and guidelines for TypeScript/JavaScript and C# projects at TSN Labs.

## 📁 File Structure

### Documentation Files

- **`Coding Style Guidelines - JS.md`** - JavaScript & TypeScript coding standards
  - Naming conventions
  - Code structure and formatting
  - Functions, objects, and arrays
  - Type annotations (TypeScript)
  - Best practices

- **`Coding Style Guidelines - CSharp.md`** - C# coding standards
  - Naming conventions
  - Code structure and file organization
  - Properties and methods
  - Collections and LINQ
  - Null handling and pattern matching
  - Async/await best practices

- **`Code Review Standards.md`** - Code review process and guidelines
  - PR requirements and checklist
  - CI/CD gating rules
  - Comment guidelines
  - Response guidelines
  - Best practices for reviewers and authors

### Configuration Files

- **`.eslintrc.json`** - ESLint configuration for JavaScript/TypeScript
  - Naming conventions enforcement
  - TypeScript rules
  - Code quality rules
  - Import/export organization
  - Error prevention

- **`.prettierrc.json`** - Prettier code formatter configuration
  - 120 character line length
  - Single quotes for strings
  - Trailing commas (all)
  - 2-space indentation
  - LF line endings

- **`.prettierignore`** - Files to exclude from Prettier formatting

---

## 🚀 Getting Started

### Setup for JavaScript/TypeScript Projects

1. **Install dependencies:**
```bash
npm install --save-dev eslint @typescript-eslint/eslint-plugin @typescript-eslint/parser prettier eslint-config-prettier eslint-plugin-import
```

2. **Copy ESLint configuration:**
```bash
cp .eslintrc.json /path/to/your/project/
```

3. **Copy Prettier configuration:**
```bash
cp .prettierrc.json /path/to/your/project/
cp .prettierignore /path/to/your/project/
```

4. **Add to package.json scripts:**
```json
{
  "scripts": {
    "lint": "eslint src --ext .ts,.tsx,.js",
    "lint:fix": "eslint src --ext .ts,.tsx,.js --fix",
    "format": "prettier --write \"src/**/*.{ts,tsx,js,json,md}\"",
    "format:check": "prettier --check \"src/**/*.{ts,tsx,js,json,md}\""
  }
}
```

5. **Setup Git hooks (optional but recommended):**
```bash
npm install --save-dev husky lint-staged

npx husky install
npx husky add .husky/pre-commit "npm run lint:fix && npm run format"
```

### Setup for C# Projects

1. **Install StyleCop Analyzers:**
```bash
dotnet add package StyleCop.Analyzers
```

2. **Configure in .editorconfig:**
```
[*.cs]
dotnet_diagnostic.SA1600.severity = warning
dotnet_diagnostic.SA1601.severity = warning
# ... other rules
```

---

## 📋 Key Guidelines Summary

### JavaScript/TypeScript

| Item | Standard |
|------|----------|
| Indentation | 2 spaces |
| Line Length | 120 characters |
| Strings | Single quotes + template literals |
| Semicolons | Always |
| Naming | camelCase (variables), PascalCase (classes), UPPER_SNAKE_CASE (constants) |
| Equality | Always use === and !== |
| Functions | Arrow functions for callbacks, declarations for top-level |
| Async | Use async/await, avoid promises chains |

### C#

| Item | Standard |
|------|----------|
| Indentation | 4 spaces |
| Line Length | 120 characters |
| Naming | PascalCase (public), camelCase with _ prefix (private) |
| Braces | Allman style (opening on new line) |
| Properties | Auto-properties or expression-bodied |
| Async | Suffix with 'Async', use async/await |
| Interfaces | Prefix with 'I' |
| Exceptions | Always specify exceptions in catch blocks |

### Code Review

| Rule | Requirement |
|------|-------------|
| PR Size | < 500 lines (small PRs) |
| Tests | Unit + Integration tests required |
| Response Time | 14 days maximum before auto-close |
| TypeScript | No `ts-ignore`, enable strict mode |
| Code Duplication | Reuse existing components |

---

## ✅ Pre-Commit Checklist

### Before Creating a Pull Request

- [ ] Tests written and passing
- [ ] Code follows style guidelines
- [ ] ESLint/StyleCop passes
- [ ] Prettier formatting applied
- [ ] Self-review completed
- [ ] No console.log or debugger statements
- [ ] No hardcoded secrets or credentials
- [ ] Documentation updated
- [ ] Commit messages are descriptive

---

## 🛠️ Tools

### Required
- **ESLint** - JavaScript/TypeScript linting
- **Prettier** - Code formatter
- **TypeScript** - Static type checking

### Optional but Recommended
- **Husky** - Git hooks
- **lint-staged** - Run linters on staged files
- **EditorConfig** - IDE formatting consistency

### Installation

```bash
npm install --save-dev \
  eslint \
  @typescript-eslint/eslint-plugin \
  @typescript-eslint/parser \
  prettier \
  eslint-config-prettier \
  eslint-plugin-import \
  husky \
  lint-staged
```

---

## 📚 Resources

### JavaScript/TypeScript
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [ESLint Rules](https://eslint.org/docs/rules/)
- [Prettier Docs](https://prettier.io/docs/)

### C#
- [Microsoft C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- [.NET Framework Design Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/)
- [StyleCop Analyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers)

---

## 🤝 Contributing

### When Updating Standards

1. Update relevant `.md` file
2. Update configuration files if needed
3. Create PR with clear description
4. Ensure team consensus
5. Update this README if structure changes

### Reporting Issues

If you find:
- Conflicts in guidelines
- Missing coverage
- Outdated information

Please create an issue or contact the Tech Lead.

---

## 📝 Document Versions

| File | Last Updated | Version |
|------|--------------|---------|
| Coding Style Guidelines - JS.md | Nov 24, 2025 | 1.0 |
| Coding Style Guidelines - CSharp.md | Nov 24, 2025 | 1.0 |
| Code Review Standards.md | Nov 24, 2025 | 1.1 |
| .eslintrc.json | Nov 24, 2025 | 1.0 |
| .prettierrc.json | Nov 24, 2025 | 1.0 |

---

## 📧 Contact

**Maintained by:** TSN Development Team

**Questions?** Contact the Tech Lead or post in #coding-standards channel

---

*Last Updated: November 24, 2025*
