# Quick Reference Guide

## ⚡ 30-Second Standards

### JavaScript/TypeScript

```javascript
// ✅ DO
const maxRetries = 3;           // camelCase variables
const MAX_ATTEMPTS = 5;         // UPPER_SNAKE_CASE constants
class UserService { }           // PascalCase classes
const doubled = arr.map(x => x * 2);  // Arrow functions
const name = 'Alice';           // Single quotes
const greeting = `Hi, ${name}`; // Template literals
if (value === 42) { }           // === not ==
await fetchData();              // async/await
```

```typescript
// ✅ DO - TypeScript
interface User { }              // PascalCase
type Status = 'active' | 'inactive';  // Union types
function process(data: string): number { return 0; }  // Explicit types
const user: User = new User();  // Type annotations
```

```javascript
// ❌ DON'T
const $maxRetries = 3;          // Avoid $ prefix
const max_retries = 3;          // camelCase for variables
var x = 5;                       // Use const/let not var
data.forEach(function(item) {}); // Use arrow functions
const name = "Bob";             // Use single quotes
if (value == 42) { }            // Use === not ==
console.log('debug');           // Remove before commit
```

---

### C#

```csharp
// ✅ DO
public class UserService { }           // PascalCase
private readonly string _apiUrl;       // _camelCase for private
public string FirstName { get; set; }  // Properties for access
public async Task<User> GetUserAsync() // Async suffix
public int GetAge() => _age;           // Expression-bodied
```

```csharp
// ❌ DON'T
public class userService { }           // Use PascalCase
private string apiUrl;                 // Use _camelCase and readonly
public string firstName;               // Use properties not fields
public async void LoadData() { }       // Return Task, not void
```

---

## 📋 Code Review Standards (Quick Reference)

### PR Naming Rules

**Format:** `<type>(<scope>): <subject>`

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation
- `style` - Formatting/style (no logic change)
- `refactor` - Code refactoring
- `perf` - Performance improvement
- `test` - Tests
- `chore` - Build, deps, tooling
- `ci` - CI/CD configuration

**Examples:**
```
feat(auth): add OAuth2 authentication
fix(api): resolve null reference in user service
docs(readme): update installation instructions
perf(db): optimize query performance
test(auth): add OAuth2 unit tests
```

**Rules:**
- ✅ Use lowercase
- ✅ Be descriptive (30-50 chars)
- ✅ Use imperative mood ("add", not "added")
- ❌ Don't use vague names
- ❌ Don't exceed 50 characters

### Branch Naming Rules

**Format:** `<type>/<scope>-<description>`

**Types:**
- `feature/` - New feature
- `fix/` - Bug fix
- `refactor/` - Code refactoring
- `perf/` - Performance improvement
- `docs/` - Documentation
- `test/` - Tests
- `chore/` - Build, deps, tooling
- `ci/` - CI/CD configuration

**Examples:**
```
feature/user-authentication
fix/cart-price-calculation
refactor/api-service-layer
perf/database-query-optimization
test/stripe-webhook-handling
docs/api-endpoint-documentation
chore/upgrade-typescript-v5
ci/github-actions-deployment
```

**Rules:**
- ✅ Use lowercase only
- ✅ Use hyphens to separate words
- ✅ Match branch type to PR type
- ✅ Keep under 50 characters
- ❌ Don't use UPPERCASE, underscores, or spaces
- ❌ Don't use vague names (e.g., `fix/stuff`)
- ❌ Delete branch after merge

**Protected Branches:**
- 🛡️ `main` - 2 approvals required
- 🛡️ `develop` - 1 approval required
- 🛡️ `staging` - 1 approval required

### PR Requirements
- **Tests:** Unit + Integration tests **required**
- **Size:** < 500 lines (Large PRs must be split)
- **TypeScript:** No `ts-ignore`, strict mode enabled
- **Duplication:** Reuse existing components
- **Response:** Address feedback within **14 days** or PR auto-closes
- **Naming:** Follow `<type>(<scope>): <subject>` format

### PR Checklist (Author)

**Before Submitting:**
- [ ] Tests included (unit + integration)
- [ ] All tests passing locally
- [ ] Code follows style guide
- [ ] No TypeScript errors or `ts-ignore`
- [ ] No code duplication
- [ ] No debug statements (console.log, debugger)
- [ ] Self-review completed
- [ ] Documentation updated

### PR Checklist (Reviewer)

**Quick Review Focus:**
- [ ] Tests present and meaningful
- [ ] Code follows style guide
- [ ] No TypeScript violations
- [ ] Logic is correct, handles edge cases
- [ ] Security best practices followed
- [ ] No obvious performance issues
- [ ] Documentation adequate

### Comment Types

| Type | Symbol | Use When |
|------|--------|----------|
| **Blocking** | 🚫 | Must fix before merge |
| **Suggestion** | ⚠️ | Important improvement |
| **Nitpick** | 💡 | Minor suggestion |
| **Question** | ❓ | Need clarification |
| **Praise** | ✅ | Good work! |

### PR Response Rules

**For Authors:**
- Respond to **all comments**
- Mark conversations as **resolved** after fixing
- **14-day deadline** to respond

**For Reviewers:**
- First response within **4-8 hours** (depends on priority)
- Re-review after changes
- Approve or request more changes

### Auto-Reject Scenarios

❌ PR will auto-close if:
- No tests provided (after 14 days)
- PR too large (> 500 lines, not segmented)
- No response to feedback (14 days)
- Typo-only changes (insufficient)

---

## 🔧 ESLint/Prettier Commands

```bash
# Check code
npm run lint

# Fix automatically
npm run lint:fix

# Format code
npm run format

# Check format
npm run format:check

# All together
npm run lint:fix && npm run format
```

---

## 📁 Find Guidelines

### By Language
- **JavaScript/TypeScript** → `Coding Style Guidelines - JS.md`
- **C#** → `Coding Style Guidelines - CSharp.md`
- **Code Review** → `Code Review Standards.md`

### By Topic
- **Setup Instructions** → `README.md`
- **Naming Rules** → Relevant .md file (section 1)
- **Formatting** → Relevant .md file (section 2)
- **PR Process** → `Code Review Standards.md`

---

## 🚀 Setup (5 minutes)

```bash
# 1. Install tools
npm install --save-dev eslint prettier @typescript-eslint/eslint-plugin

# 2. Copy configs
cp .eslintrc.json .prettierrc.json your-project/

# 3. Add scripts to package.json
# (See README.md)

# 4. Run once
npm run lint:fix && npm run format

# Done! ✅
```

---

## ❓ Common Questions

**Q: Should I use `any` in TypeScript?**  
A: No. Use `unknown` with type guards instead.

**Q: Can I ignore ESLint rules?**  
A: Only with `// eslint-disable-next-line` + reason comment.

**Q: How many spaces for indentation?**  
A: **2 spaces** (JavaScript), **4 spaces** (C#).

**Q: Should I commit node_modules?**  
A: No. Add to .gitignore.

**Q: What line length limit?**  
A: **120 characters** max.

**Q: Async void methods - allowed?**  
A: Only for event handlers. Use `Task` everywhere else.

**Q: How long before PR auto-closes?**  
A: **14 days** without response.

**Q: Can PRs be larger?**  
A: Preferably < 500 lines. Larger PRs need justification.

---

## 🔗 External Resources

- [ESLint Docs](https://eslint.org/docs/rules/)
- [Prettier Docs](https://prettier.io/docs/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Microsoft C# Guidelines](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)

---

## 📞 Need Help?

1. **Check README.md** - Setup and general questions
2. **Read full guidelines** - Language-specific file
3. **Contact Tech Lead** - For clarifications
4. **Ask in #coding-standards** - Team questions

---

**Print this page or bookmark it! 🔖**

*Quick Reference - November 24, 2025*
