# Repository Structure Guide

## 📊 File Organization

```
TSNCodeStandards/
│
├── 📚 DOCUMENTATION (Guidelines)
│   ├── Coding Style Guidelines - JS.md        ← JavaScript & TypeScript
│   ├── Coding Style Guidelines - CSharp.md    ← C# only
│   └── Code Review Standards.md               ← Review process
│
├── ⚙️ CONFIGURATION (Automation)
│   ├── .eslintrc.json                         ← ESLint rules
│   ├── .prettierrc.json                       ← Prettier formatting
│   ├── .eslintignore                          ← ESLint exclusions
│   └── .prettierignore                        ← Prettier exclusions
│
└── 🚀 QUICK START (Setup & Reference)
    ├── README.md                              ← Setup guide
    └── QUICK_REFERENCE.md                     ← 30-second guide

```

---

## 🎯 Which File Should I Use?

### I'm Setting Up a Project

1. **First:** Read [`README.md`](./README.md)
2. **Then:** Copy config files to your project
3. **Follow:** Setup instructions in README

### I'm Writing JavaScript/TypeScript Code

1. **Guidelines:** [`Coding Style Guidelines - JS.md`](./Coding%20Style%20Guidelines%20-%20JS.md)
2. **ESLint:** Uses `.eslintrc.json` (automatic checks)
3. **Prettier:** Uses `.prettierrc.json` (automatic formatting)
4. **Quick Ref:** [`QUICK_REFERENCE.md`](./QUICK_REFERENCE.md)

### I'm Writing C# Code

1. **Guidelines:** [`Coding Style Guidelines - CSharp.md`](./Coding%20Style%20Guidelines%20-%20CSharp.md)
2. **Tools:** StyleCop Analyzers (install separately)
3. **Quick Ref:** [`QUICK_REFERENCE.md`](./QUICK_REFERENCE.md)

### I'm Reviewing a Pull Request

1. **Process:** [`Code Review Standards.md`](./Code%20Review%20Standards.md)
2. **Checklist:** Author & Reviewer sections
3. **Comments:** Guidelines for feedback

### I Want a Quick Overview

→ [`QUICK_REFERENCE.md`](./QUICK_REFERENCE.md) (⚡ 5 min read)

---

## 📊 Content Distribution

### Guidelines (What to Follow)

| Language | File | Content |
|----------|------|---------|
| JavaScript | `Coding Style Guidelines - JS.md` | Naming, formatting, functions, best practices |
| TypeScript | `Coding Style Guidelines - JS.md` | Types, interfaces, generics, null safety |
| C# | `Coding Style Guidelines - CSharp.md` | Properties, LINQ, async/await, patterns |
| Reviews | `Code Review Standards.md` | PR process, checklist, feedback guidelines |

### Configuration (How to Enforce)

| Tool | File | Purpose |
|------|------|---------|
| ESLint | `.eslintrc.json` | Check JavaScript/TypeScript for style violations |
| Prettier | `.prettierrc.json` | Auto-format code consistently |
| ESLint | `.eslintignore` | Exclude files from ESLint checks |
| Prettier | `.prettierignore` | Exclude files from Prettier formatting |

### Reference (Quick Lookup)

| File | Purpose |
|------|---------|
| `README.md` | Setup, tools, quick tables |
| `QUICK_REFERENCE.md` | 30-second standard examples |

---

## 🔄 Decision Tree

```
START
  │
  ├─ Setting up a project?
  │  └─ YES → README.md → Copy config files
  │  └─ NO → Continue
  │
  ├─ Writing code?
  │  ├─ YES, JavaScript/TypeScript?
  │  │  └─ YES → Coding Style Guidelines - JS.md
  │  │  └─ NO → C#?
  │  │     └─ YES → Coding Style Guidelines - CSharp.md
  │  └─ NO → Continue
  │
  ├─ Need quick answer?
  │  └─ YES → QUICK_REFERENCE.md
  │  └─ NO → Continue
  │
  ├─ Reviewing PR?
     └─ YES → Code Review Standards.md
     └─ NO → Continue

## 🔗 Cross-References

### From JavaScript Guidelines
- **Code Review:** See `Code Review Standards.md` for PR process
- **Tools:** See `README.md` for ESLint setup
- **Quick Examples:** See `QUICK_REFERENCE.md`

### From C# Guidelines
- **Code Review:** See `Code Review Standards.md` for PR process
- **Setup:** See `README.md` for project setup
- **Quick Examples:** See `QUICK_REFERENCE.md`

### From Code Review Standards
- **JS/TS Code:** See `Coding Style Guidelines - JS.md`
- **C# Code:** See `Coding Style Guidelines - CSharp.md`
- **Setup:** See `README.md`

---

## 🆘 Troubleshooting

### "I can't find the rule I'm looking for"

1. Check `QUICK_REFERENCE.md` for common cases
2. Search in language-specific guideline
3. Check `Code Review Standards.md` if PR-related
4. Ask in #coding-standards

### "ESLint/Prettier not working"

1. Verify config files are in project root
2. Check `README.md` setup section
3. Verify dependencies installed: `npm install --save-dev eslint prettier`
4. Run: `npm run lint:fix && npm run format`

### "I disagree with a rule"

1. Note the rule
2. Check guideline rationale
3. Propose alternative
4. Discuss with Tech Lead
5. Update if consensus reached

---

## 📈 Version History

| Date | Change | Files |
|------|--------|-------|
| Nov 24, 2025 | Initial split & configs | Created 6 new files |
| Nov 24, 2025 | Add README & Quick Ref | 2 new files |
| - | - | - |

---

## 📞 Support Channels

| Question | Channel |
|----------|---------|
| How do I set up? | README.md → Tech Lead |
| What's the rule? | Language-specific guideline |
| How do I review? | Code Review Standards.md |
| Need quick answer? | QUICK_REFERENCE.md |
| Found a bug/typo? | GitHub issue |
| General questions? | #coding-standards channel |

---

*Repository Structure Guide - November 24, 2025*
