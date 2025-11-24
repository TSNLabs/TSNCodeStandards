# 📑 TSN Coding Standards - Complete Index

**Last Updated:** November 24, 2025  
**Version:** 1.0

---

## 🚀 Quick Links

| Document | Purpose | Read Time |
|----------|---------|-----------|
| **[README.md](./README.md)** | Setup guide & overview | 5 min |
| **[QUICK_REFERENCE.md](./QUICK_REFERENCE.md)** | 30-second standards | 2 min |
| **[Coding Style Guidelines - JS.md](./Coding%20Style%20Guidelines%20-%20JS.md)** | JavaScript/TypeScript | 20 min |
| **[Coding Style Guidelines - CSharp.md](./Coding%20Style%20Guidelines%20-%20CSharp.md)** | C# guidelines | 20 min |
| **[Code Review Standards.md](./Code%20Review%20Standards.md)** | PR & review process | 25 min |

---

## 📂 Complete File List

### 📚 **Guidelines** (What to Follow)

#### 1. **Coding Style Guidelines - JS.md**
   - 📍 Location: Root directory
   - 🎯 For: JavaScript & TypeScript developers
   - 📖 Covers:
     - Naming conventions (camelCase, PascalCase, UPPER_SNAKE_CASE)
     - Code structure (2-space indentation, 120 chars max)
     - Functions, objects, arrays
     - TypeScript specifics (interfaces, types, generics, null safety)
     - Best practices and examples
   - ⏱️ Read time: 20-30 minutes
   - 🔗 Related: `.eslintrc.json`, `.prettierrc.json`

#### 2. **Coding Style Guidelines - CSharp.md**
   - 📍 Location: Root directory
   - 🎯 For: C# developers
   - 📖 Covers:
     - Naming conventions (PascalCase, camelCase with underscore)
     - Code structure (4-space indentation, Allman style)
     - Properties and methods
     - LINQ and collections
     - Null handling and pattern matching
     - Async/await patterns
     - Error handling and records
   - ⏱️ Read time: 20-30 minutes
   - 🔗 Related: StyleCop Analyzers, .editorconfig

#### 3. **Code Review Standards.md**
   - 📍 Location: Root directory
   - 🎯 For: Code reviewers and PR authors
   - 📖 Covers:
     - PR requirements and best practices
     - Required reviewers and review process
     - PR checklist (author & reviewer)
     - CI/CD gating requirements
     - Review guidelines and comment standards
     - Response guidelines
     - Tools and automation
   - ⏱️ Read time: 25 minutes
   - 🔗 Related: All language guides

---

### ⚙️ **Configuration** (How to Enforce)

#### 4. **.eslintrc.json**
   - 📍 Location: Root directory
   - 🎯 For: JavaScript/TypeScript projects
   - ⚙️ Purpose: ESLint configuration for automated code quality checks
   - 🔧 Includes:
     - Naming convention rules (camelCase, PascalCase, UPPER_SNAKE_CASE)
     - TypeScript strict rules (no `any`, explicit return types)
     - Code quality rules (2-space indent, 120 char limit, semicolons)
     - Import/export organization
     - Error prevention (===, no floating promises)
     - Test file overrides
   - 📝 Key setting: `extends: ["eslint:recommended", "plugin:@typescript-eslint/recommended", "prettier"]`
   - 🚀 Usage:
     ```bash
     npm run lint              # Check
     npm run lint:fix          # Auto-fix
     ```

#### 5. **.prettierrc.json**
   - 📍 Location: Root directory
   - 🎯 For: All JavaScript/TypeScript files
   - ⚙️ Purpose: Prettier code formatter configuration
   - 🔧 Settings:
     - Print width: 120 characters
     - Tab width: 2 spaces
     - Single quotes: true
     - Trailing comma: all (for multiline)
     - Semicolons: true
     - Arrow parens: always
   - 🚀 Usage:
     ```bash
     npm run format            # Format all files
     npm run format:check      # Check format only
     ```

#### 6. **.eslintignore**
   - 📍 Location: Root directory
   - 🎯 For: ESLint exclusions
   - 📝 Excludes: node_modules, build, dist, config files, lock files, IDE settings

#### 7. **.prettierignore**
   - 📍 Location: Root directory
   - 🎯 For: Prettier exclusions
   - 📝 Excludes: node_modules, build, dist, lock files, generated files, IDE settings

---

### 🚀 **Quick Start** (Setup & Reference)

#### 8. **README.md**
   - 📍 Location: Root directory
   - 📖 Purpose: Setup guide and overview
   - 📋 Sections:
     - File structure explanation
     - Setup instructions for JS/TS and C#
     - Key guidelines summary (tables)
     - Pre-commit checklist
     - Tools and resources
     - Document versions
   - ⏱️ Read time: 5-10 minutes
   - 🎯 Best for: New team members, project setup

#### 9. **QUICK_REFERENCE.md**
   - 📍 Location: Root directory
   - 📖 Purpose: 30-second reference guide
   - 📋 Sections:
     - JavaScript/TypeScript (code examples)
     - C# (code examples)
     - PR checklist (short form)
     - ESLint/Prettier commands
     - Common questions (FAQs)
     - External resources
   - ⏱️ Read time: 2-5 minutes
   - 🎯 Best for: Quick lookups, common questions

#### 10. **STRUCTURE_GUIDE.md**
   - 📍 Location: Root directory
   - 📖 Purpose: Repository navigation guide
   - 📋 Sections:
     - File organization diagram
     - Decision tree for finding files
     - Content distribution matrix
     - Learning path for new members
     - Coverage matrix
     - Troubleshooting guide
   - ⏱️ Read time: 10 minutes
   - 🎯 Best for: Navigation and learning path

---

---

## 🎯 File Selection Guide

### "I want to..."

| Goal | Go To | Time |
|------|-------|------|
| **Setup ESLint/Prettier** | README.md → Copy configs | 5 min |
| **Learn JavaScript standards** | Coding Style Guidelines - JS.md | 20 min |
| **Learn TypeScript standards** | Coding Style Guidelines - JS.md | 20 min |
| **Learn C# standards** | Coding Style Guidelines - CSharp.md | 20 min |
| **Learn PR process** | Code Review Standards.md | 25 min |
| **Get quick answer** | QUICK_REFERENCE.md | 2 min |
| **Understand naming rules** | Language guide or QUICK_REFERENCE.md | 5 min |
| **Find specific guideline** | STRUCTURE_GUIDE.md (decision tree) | 5 min |
| **Get ESLint/Prettier commands** | QUICK_REFERENCE.md or README.md | 2 min |

---

## 📊 Statistics

### Content Overview

| Category | Files | Lines | Purpose |
|----------|-------|-------|---------|
| Guidelines | 3 | ~950 | What to follow |
| Configuration | 4 | ~400 | How to enforce |
| Quick Start | 4 | ~800 | Setup & reference |
| **TOTAL** | **11** | **~2,150** | Complete standards |

### Language Coverage

| Language | Guideline | Config | Auto-Check |
|----------|-----------|--------|------------|
| JavaScript | ✅ | ✅ | ESLint |
| TypeScript | ✅ | ✅ | ESLint |
| C# | ✅ | ⚠️ | StyleCop |

### Setup Time

| Task | Time |
|------|------|
| Copy configs | 2 min |
| Install dependencies | 2 min |
| Add npm scripts | 2 min |
| First lint/format | 1 min |
| **Total** | **7 min** |

---

## 🔄 Recommended Reading Order

### For Developers (Any Language)

1. ⏱️ 5 min: `QUICK_REFERENCE.md` - Get overview
2. ⏱️ 5 min: `README.md` - Understand structure
3. ⏱️ 20 min: Language-specific guideline
4. ⏱️ 25 min: `Code Review Standards.md` - Learn PR process
5. 📚 Bookmark `QUICK_REFERENCE.md` for reference

### For Project Setup

1. ⏱️ 5 min: `README.md` - Setup instructions
2. ⏱️ 5 min: Copy config files to project
3. ⏱️ 2 min: Install dependencies
4. ⏱️ 2 min: Update package.json scripts
5. ✅ Done - Run `npm run lint:fix && npm run format`

### For Code Reviewers

1. ⏱️ 5 min: `QUICK_REFERENCE.md` - Standards overview
2. ⏱️ 25 min: `Code Review Standards.md` - Review process
3. ⏱️ 20 min: Language-specific guideline
4. ✅ Ready to review code

### For New Team Members (First Week)

- **Day 1:** README.md + QUICK_REFERENCE.md
- **Day 2-3:** Language-specific guideline
- **Day 4-5:** Code Review Standards.md + setup tools
- **Day 6+:** Start contributing with tools configured

---

## 📱 File Relationships

```
README.md (Setup Guide)
├── Points to: Coding Style Guidelines - JS.md
├── Points to: Coding Style Guidelines - CSharp.md
├── Points to: Code Review Standards.md
└── Explains: .eslintrc.json, .prettierrc.json

Coding Style Guidelines - JS.md
├── Enforced by: .eslintrc.json
├── Formatted by: .prettierrc.json
├── References: Code Review Standards.md
└── Quick ref: QUICK_REFERENCE.md

Coding Style Guidelines - CSharp.md
├── Enforced by: StyleCop Analyzers
├── References: Code Review Standards.md
└── Quick ref: QUICK_REFERENCE.md

Code Review Standards.md
├── Uses: Coding Style Guidelines - JS.md
├── Uses: Coding Style Guidelines - CSharp.md
└── Configured by: .eslintrc.json (CI/CD gating)

QUICK_REFERENCE.md
├── Summarizes: Coding Style Guidelines - JS.md
├── Summarizes: Coding Style Guidelines - CSharp.md
├── Summarizes: Code Review Standards.md
└── References: QUICK_REFERENCE.md (commands)
```

---

## ✅ Completeness Checklist

### Guidelines Coverage

- ✅ JavaScript guidelines documented
- ✅ TypeScript guidelines documented
- ✅ C# guidelines documented
- ✅ Code review standards documented
- ✅ Best practices documented

### Configuration Coverage

- ✅ ESLint configuration created
- ✅ Prettier configuration created
- ✅ ESLint ignore file created
- ✅ Prettier ignore file created

### Documentation Coverage

- ✅ Setup guide (README)
- ✅ Quick reference guide
- ✅ Migration summary
- ✅ Structure guide
- ✅ This index file

### Tool Support

- ✅ ESLint automation (JavaScript/TypeScript)
- ✅ Prettier automation
- ✅ StyleCop reference (C#)
- ✅ Commands documented

---

## 🔍 Search/Index

### By Topic

**Naming Conventions:**
- JavaScript: Coding Style Guidelines - JS.md § 1
- TypeScript: Coding Style Guidelines - JS.md § 1
- C#: Coding Style Guidelines - CSharp.md § 1

**Formatting:**
- Code structure: Language guideline § 2
- Spacing: .eslintrc.json + .prettierrc.json

**Functions:**
- JavaScript: Coding Style Guidelines - JS.md § 3
- TypeScript: Coding Style Guidelines - JS.md § 4-6
- C#: Coding Style Guidelines - CSharp.md § 4

**Testing:**
- Requirements: Code Review Standards.md (PR Checklist)
- Best practices: Language guideline (General Best Practices)

**Async/Await:**
- JavaScript: Coding Style Guidelines - JS.md § 6
- TypeScript: Coding Style Guidelines - JS.md § 6
- C#: Coding Style Guidelines - CSharp.md § 7

---

## 📞 Support

| Question | File | Section |
|----------|------|---------|
| Where do I start? | README.md | Getting Started |
| How do I set up? | README.md | Setup Instructions |
| What are the standards? | QUICK_REFERENCE.md | Any section |
| More details on standards? | Language-specific guideline | Relevant section |
| How do I review PRs? | Code Review Standards.md | Complete file |
| How do I fix ESLint errors? | README.md | Tools section |
| Where's the decision tree? | STRUCTURE_GUIDE.md | Decision Tree |

---

## 🎓 Learning Resources

### External Links (in all files)

- **JavaScript:** Airbnb Style Guide, Google JavaScript Style Guide
- **TypeScript:** TypeScript Handbook, TypeScript Best Practices
- **C#:** Microsoft C# Guidelines, .NET Design Guidelines
- **Tools:** ESLint, Prettier, StyleCop documentation

---

## 📅 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Nov 24, 2025 | Initial release - split files & added configs |

---

## 🎯 Next Steps

1. **Read:** Choose starting document from Quick Links above
2. **Setup:** Follow README.md setup instructions
3. **Practice:** Create test PR to verify tools work
4. **Review:** Reference guides when needed
5. **Feedback:** Report issues or improvements

---

**Complete Index - November 24, 2025**
