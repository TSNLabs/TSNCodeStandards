# Code Review Standards

## Table of Contents
- [Overview](#overview)
- [Pull Request Process](#pull-request-process)
- [Required Reviewers](#required-reviewers)
- [PR Checklist](#pr-checklist)
- [CI/CD Gating](#cicd-gating)
- [Review Guidelines](#review-guidelines)
- [Comment Guidelines](#comment-guidelines)
- [Response Guidelines](#response-guidelines)
- [Best Practices](#best-practices)
- [Tools and Automation](#tools-and-automation)

---

## Overview

Code reviews are a critical part of our development process. They help us:
- **Maintain code quality** and consistency
- **Catch bugs** before they reach production
- **Share knowledge** across the team
- **Ensure adherence** to coding standards
- **Improve security** and performance
- **Foster collaboration** and learning

### Core Principles
1. **Be respectful and constructive** - We're reviewing code, not people
2. **Be thorough but timely** - Balance quality with velocity
3. **Be specific** - Provide actionable feedback
4. **Be open-minded** - Consider alternative approaches
5. **Be collaborative** - Work together to find the best solution

---

## Pull Request Process

### 1. PR Requirements

#### General Requirements
- **Focus:** One feature or fix per PR (keep PRs small)
- **Tests Required:** Unit tests, integration tests, and workflow tests must be included
- **Style Guide:** Follow project coding standards (formatting, naming, indentation)
- **TypeScript:** No `ts-ignore`, ensure TypeScript compliance
- **No Duplication:** Reuse existing components and logic
- **Spell Check:** Use spell-checking tools to avoid typos

#### PR Title Format

Follow the **Conventional Commits** specification:

```
<type>(<scope>): <subject>
```

##### Type Options

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(auth): add OAuth2 support` |
| `fix` | Bug fix | `fix(api): resolve null reference in user service` |
| `docs` | Documentation | `docs(readme): update installation steps` |
| `style` | Formatting/style (no logic change) | `style(ui): fix button alignment` |
| `refactor` | Code refactoring | `refactor(api): extract user service logic` |
| `perf` | Performance improvement | `perf(db): add query indexing` |
| `test` | Tests | `test(auth): add OAuth2 unit tests` |
| `chore` | Build, deps, tooling | `chore(deps): upgrade eslint to v8` |
| `ci` | CI/CD config | `ci(github): add deployment workflow` |

##### Naming Rules

**DO ✅**
- Use **lowercase** for type and subject
- Use **imperative mood** ("add" not "added", "fix" not "fixed")
- Use **descriptive scope** (component, service, module name)
- Keep subject **30-50 characters** max
- Be **specific** and **clear**

**DON'T ❌**
- Don't capitalize types (`Feat` ❌, `feat` ✅)
- Don't exceed 50 characters in subject
- Don't use vague scopes (`api: stuff` ❌)
- Don't end with periods
- Don't mix multiple concerns

##### Examples

✅ **Good PR Names**
```
feat(auth): add OAuth2 authentication
fix(api): resolve null reference in user service
refactor(components): extract button logic into reusable hook
perf(db): add composite index on user_id and created_at
test(payment): add stripe integration tests
docs(api): update endpoint documentation
chore(deps): upgrade typescript to v5.0
```

❌ **Poor PR Names**
```
Update stuff
Fixed bugs
Added things
feat: oauth
Feature (too vague)
fix(a): null
FEAT(API): LONG SUBJECT THAT EXCEEDS FIFTY CHARACTERS AND IS TOO MUCH
```

#### Branch Naming Rules

Follow consistent branch naming conventions for better organization and automation:

**Format:** `<type>/<scope>-<description>`

##### Branch Type Prefixes

| Type | Purpose | Example |
|------|---------|---------|
| `feature/` | New feature development | `feature/auth-oauth2-support` |
| `fix/` | Bug fixes | `fix/api-null-reference` |
| `refactor/` | Code refactoring | `refactor/extract-user-service` |
| `perf/` | Performance improvements | `perf/db-query-optimization` |
| `docs/` | Documentation updates | `docs/api-endpoint-guide` |
| `test/` | Test additions | `test/payment-integration` |
| `chore/` | Build, deps, tooling | `chore/upgrade-eslint` |
| `ci/` | CI/CD configuration | `ci/github-deployment-workflow` |

##### Branch Naming Rules

**DO ✅**
- Use **lowercase** only
- Use **hyphens** to separate words (kebab-case)
- Use **descriptive names** that match the PR title scope
- Keep branch names **under 50 characters**
- Match branch type to PR type
- Use **forward slash** to separate type from name
- Delete branches after merge

**DON'T ❌**
- Don't use **UPPERCASE** letters
- Don't use **underscores** or spaces
- Don't use **vague names** (`fix/stuff`, `update/thing`)
- Don't exceed 50 characters
- Don't include **issue numbers** in branch name only (put in PR description)
- Don't create permanent branches for one-off work
- Don't leave stale branches

##### Branch Naming Examples

✅ **Good Branch Names**
```
feature/user-authentication
feature/payment-gateway-integration
fix/cart-price-calculation
fix/memory-leak-in-dashboard
refactor/api-service-layer
perf/database-query-optimization
test/stripe-webhook-handling
docs/api-documentation-update
chore/upgrade-typescript-to-v5
ci/add-github-actions-workflow
```

❌ **Poor Branch Names**
```
myBranch                    // No prefix, unclear
feature/oauth               // Too vague
feature/auth/oauth2-support // Too nested
update-stuff                // No prefix, unclear
FIX/UPPERCASE              // Wrong format
feature/BIG_UPDATE         // Uppercase and underscores
new_feature_for_api_stuff  // Underscores, no prefix
work-in-progress           // No type prefix
```

##### Protected Branches

Do **NOT** push directly to:
- `main` - Production branch (requires 2 approvals)
- `develop` - Development branch (requires 1 approval)
- `staging` - Staging branch (requires 1 approval)

Always create a feature branch and submit a PR.

#### Quick PR Checklist
- [ ] Tests included (unit + integration)
- [ ] Code follows style guide
- [ ] No TypeScript errors or `ts-ignore`
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] Single focused change

### 2. PR Size Guidelines

| Size | Lines Changed | Status |
|------|---------------|---------|
| **Small** | < 500 | ✅ Accepted |
| **Large** | > 500 | ⚠️ Must split into smaller PRs |

**Rule:** Large or multifaceted PRs will be returned for segmentation.

### 3. Response Timeline

**14-Day Rule:** 
- Address requested changes within **14 days**
- PRs with no response will be **auto-closed**
- Can be reopened once changes are applied

### 4. Auto-Rejection Scenarios

PRs will be automatically closed if:
- ❌ No tests provided (after 14 days)
- ❌ PR is too large and not segmented
- ❌ Typo-only changes (insufficient justification)
- ❌ New nodes/features not aligned with project scope

---

## Required Reviewers

### Reviewer Assignment Rules

#### Standard PRs
- **Minimum reviewers:** 2
- **Required approvals:** 2
- **Automatic assignment:** Round-robin within team

#### Critical PRs
Areas requiring **specialized reviewers**:

| Area | Required Reviewer |
|------|-------------------|
| Security-related changes | Security team lead |
| Database migrations | Database administrator |
| Infrastructure/DevOps | DevOps engineer |
| API contracts (breaking) | API team lead |
| Architecture changes | Tech lead or architect |
| Performance-critical code | Performance specialist |
| Public-facing features | Product owner + UX designer |

#### Auto-Assignment Configuration

**CODEOWNERS File Example:**
```
# Default owners for everything
*                           @team/developers

# Frontend
/src/frontend/*             @team/frontend-team
/src/components/*           @team/frontend-team

# Backend
/src/api/*                  @team/backend-team
/src/services/*             @team/backend-team

# Database
/migrations/*               @database-admin @tech-lead
*.sql                       @database-admin

# Infrastructure
/infrastructure/*           @team/devops
/.github/workflows/*        @team/devops
/docker/*                   @team/devops
Dockerfile                  @team/devops

# Security
/src/auth/*                 @security-lead
/src/security/*             @security-lead

# Documentation
/docs/*                     @tech-writer
*.md                        @tech-writer

# Configuration
.env.example                @tech-lead @devops-lead
/config/*                   @tech-lead
```

### Reviewer Responsibilities

#### Primary Reviewer
- Review code logic and implementation
- Check for bugs and edge cases
- Verify test coverage
- Ensure coding standards compliance
- Provide detailed feedback

#### Secondary Reviewer
- High-level architecture review
- Consistency with existing codebase
- Performance considerations
- Security implications
- Alternative approach suggestions

### Review Timing SLAs

| PR Priority | First Response | Approval Target |
|-------------|----------------|-----------------|
| **Critical** (hotfix) | 2 hours | 4 hours |
| **High** | 4 hours | 1 business day |
| **Medium** | 8 hours | 2 business days |
| **Low** | 1 business day | 3 business days |

---

## PR Checklist

### Author's Pre-Submission Checklist

#### Essential Checks
- [ ] **Tests included:** Unit + Integration + Workflow tests
- [ ] **All tests passing** locally
- [ ] **Style guide followed** (formatting, naming, linting)
- [ ] **No TypeScript errors** or `ts-ignore`
- [ ] **No code duplication** (reuse existing components)
- [ ] **No debug statements** (console.log, debugger)
- [ ] **Self-review completed**
- [ ] **Documentation updated**

#### Security & Quality
- [ ] Input validation implemented
- [ ] No hardcoded credentials or secrets
- [ ] Error handling implemented
- [ ] Edge cases covered

### Reviewer's Checklist

#### Quick Review Focus
- [ ] **Tests present and meaningful** (covers all cases)
- [ ] **Code follows style guide** consistently
- [ ] **No TypeScript violations** or ignored rules
- [ ] **Logic is correct** and handles edge cases
- [ ] **Security best practices** followed
- [ ] **No obvious performance issues**
- [ ] **Documentation adequate** for complexity

---

## CI/CD Gating

### Required CI Checks

All PRs must pass the following before merge:

- ✅ **Build:** Compilation succeeds, no errors
- ✅ **Tests:** All unit, integration, and workflow tests pass
- ✅ **Linting:** Code style and formatting checks pass
- ✅ **Security:** Dependency scan and secret detection pass
- ✅ **Coverage:** Minimum 80% test coverage maintained

### Branch Protection Rules

Configure the following branch protection rules:

#### Main/Production Branch
- ✓ Require pull request reviews before merging (2 approvals)
- ✓ Require status checks to pass before merging
- ✓ Require branches to be up to date before merging
- ✓ Require conversation resolution before merging
- ✓ Require signed commits
- ✓ Include administrators
- ✓ Restrict who can push to matching branches
- ✓ Allow force pushes: **Disabled**
- ✓ Allow deletions: **Disabled**

#### Develop Branch
- ✓ Require pull request reviews before merging (1 approval)
- ✓ Require status checks to pass before merging
- ✓ Require branches to be up to date before merging
- ✓ Require conversation resolution before merging

### Merge Strategies

#### Preferred: Squash and Merge
- **When:** Feature branches, small changes
- **Benefits:** Clean history, single commit per feature
- **Usage:** Default for most PRs

#### Merge Commit
- **When:** Release branches, preserving commit history important
- **Benefits:** Preserves full history
- **Usage:** Important features, documented development process

#### Rebase and Merge
- **When:** Linear history preferred, no merge commits
- **Benefits:** Clean, linear history
- **Usage:** Small, atomic changes

---

## Review Guidelines

### Review Process

#### Quick Review Steps
1. **Understand Context** (5 min): Read PR description and related issues
2. **Check Essentials** (10 min): Verify tests exist, code compiles, no obvious errors
3. **Code Review** (20-30 min): Review logic, security, performance
4. **Provide Feedback** (5-10 min): Leave clear, actionable comments
5. **Follow-up**: Re-review after changes, then approve/request changes

### What to Look For

**Priority Checks:**
- ✅ **Tests:** Comprehensive coverage, meaningful assertions
- ✅ **Code Quality:** Readable, no duplication, follows style guide
- ✅ **Security:** Input validation, no vulnerabilities
- ✅ **Logic:** Correct implementation, handles edge cases
- ✅ **Performance:** Efficient queries, no obvious bottlenecks
- ✅ **TypeScript:** No ignored rules, proper typing

---

## Comment Guidelines

### Types of Comments

#### 1. Blocking Issues (Must Fix)
Use for critical problems that must be addressed before merge:

```markdown
🚫 **BLOCKING:** This creates a SQL injection vulnerability. 
Use parameterized queries instead:

```typescript
// ❌ Bad - SQL injection risk
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ✅ Good - Parameterized query
const query = 'SELECT * FROM users WHERE id = ?';
const result = await db.query(query, [userId]);
```
```

**When to use:**
- Security vulnerabilities
- Critical bugs
- Breaking changes not documented
- Missing essential tests
- Major performance issues

#### 2. Important Suggestions (Should Fix)
Use for important improvements that should be addressed:

```markdown
⚠️ **SUGGESTION:** This could cause performance issues with large datasets.
Consider adding pagination:

```typescript
// Current implementation
async function getUsers() {
  return await db.query('SELECT * FROM users');
}

// Suggested improvement
async function getUsers(page = 1, pageSize = 50) {
  const offset = (page - 1) * pageSize;
  return await db.query(
    'SELECT * FROM users LIMIT ? OFFSET ?',
    [pageSize, offset]
  );
}
```
```

**When to use:**
- Performance improvements
- Code quality issues
- Missing error handling
- Incomplete test coverage
- Architecture concerns

#### 3. Minor Suggestions (Nice to Have)
Use for non-critical improvements:

```markdown
💡 **NIT:** Consider using a more descriptive variable name:

```javascript
// Less clear
const d = new Date();

// More clear
const currentDate = new Date();
```
```

**When to use:**
- Naming improvements
- Code style suggestions
- Minor refactoring opportunities
- Documentation improvements

#### 4. Questions
Use when clarification is needed:

```markdown
❓ **QUESTION:** Why is this timeout set to 5000ms? 
Is this based on SLA requirements or observed behavior?
```

#### 5. Positive Feedback
Use to acknowledge good work:

```markdown
✅ **NICE:** Great use of the strategy pattern here! 
This makes it very easy to add new payment methods.
```

```markdown
🎉 **EXCELLENT:** The test coverage here is fantastic! 
Love how you covered all the edge cases.
```

### Comment Best Practices

#### DO ✅
- **Be specific:** Point to exact lines or provide examples
- **Be constructive:** Offer solutions, not just problems
- **Be respectful:** Assume positive intent
- **Be clear:** Use simple, direct language
- **Provide context:** Explain why something is an issue
- **Acknowledge good work:** Give positive feedback
- **Ask questions:** Engage in discussion
- **Link resources:** Reference docs, articles, or examples

#### DON'T ❌
- **Don't be vague:** "This looks wrong" → Explain what's wrong
- **Don't be dismissive:** "This is terrible" → Be constructive
- **Don't nitpick excessively:** Focus on important issues
- **Don't make it personal:** Comment on code, not the person
- **Don't assume malice:** Assume good intentions
- **Don't block on style:** Use automated tools for style
- **Don't rewrite everything:** Suggest improvements, don't redesign

### Comment Examples

#### Good Comments

✅ **Clear and actionable:**
```markdown
🚫 **BLOCKING:** This `useEffect` will cause an infinite loop because 
`users` is recreated on every render. Move the API call to a separate 
function or add it to the dependency array.

```typescript
useEffect(() => {
  async function fetchUsers() {
    const data = await api.getUsers();
    setUsers(data);
  }
  fetchUsers();
}, []); // Empty dependency array - runs once on mount
```
```

✅ **Constructive with context:**
```markdown
⚠️ **SUGGESTION:** The current implementation loads all orders into 
memory, which could cause issues when users have thousands of orders. 
Consider implementing virtual scrolling or pagination.

Here's an example using pagination: [link to docs]
```

✅ **Positive reinforcement:**
```markdown
✅ **NICE:** I really appreciate how you extracted this into a reusable 
hook. The error handling and loading states are well-structured!
```

#### Poor Comments

❌ **Too vague:**
```markdown
This doesn't look right.
```

❌ **Not constructive:**
```markdown
This is a terrible way to do this. You should know better.
```

❌ **Excessive nitpicking:**
```markdown
This variable should be called `userAccountInformation` not `userInfo`.
Also, add a newline here. Also, this comment should be on line 45, not 44.
```

❌ **No explanation:**
```markdown
Change this.
```

---

## Response Guidelines

### For Authors

**Response Timeline:** Address feedback within **14 days** or PR will be auto-closed.

**DO ✅**
- Respond to all comments promptly
- Ask for clarification if unclear
- Mark conversations as resolved after fixing
- Thank reviewers for feedback

**DON'T ❌**
- Don't ignore comments or miss the 14-day deadline
- Don't take feedback personally

### For Reviewers

**Review SLA:** Provide first response within timeline based on PR priority.

**Approval:** `✅ LGTM! All concerns addressed.`
**Request Changes:** `⚠️ Blocking issues remain - see comments above.`

---

## Best Practices

### For Authors
1. **Self-review first** before requesting review
2. **Keep PRs small** (< 500 lines) and focused
3. **Include tests** - non-negotiable requirement
4. **Respond within 14 days** to avoid auto-closure
5. **Be open to feedback** and ask questions if unclear

### For Reviewers
1. **Review promptly** according to SLA
2. **Be constructive** - provide solutions, not just criticism
3. **Distinguish blocking vs non-blocking** issues clearly
4. **Give positive feedback** when deserved
5. **Focus on important issues** - don't nitpick excessively

### For Teams
1. **Rotate reviewers** to share knowledge
2. **Use automation** for style and basic checks
3. **Make reviews a priority** - block time for them
4. **Be kind and respectful** - review code, not people
5. **Learn continuously** from reviews

---

## Tools and Automation

### Essential Tools

#### Code Quality
- **ESLint** (JavaScript/TypeScript) - Linting
- **Prettier** - Code formatting
- **StyleCop** (C#) - Style enforcement
- **SonarQube/SonarCloud** - Code quality and security
- **CodeClimate** - Code quality metrics

#### Testing & Coverage
- **Jest** (JavaScript/TypeScript) - Testing framework
- **Codecov** - Coverage tracking
- **Coveralls** - Coverage reporting
- **xUnit/NUnit** (C#) - Testing frameworks

#### Security
- **Snyk** - Dependency vulnerability scanning
- **TruffleHog** - Secret detection
- **OWASP Dependency-Check** - Security scanning
- **GitHub Dependabot** - Automated dependency updates

#### PR Management
- **Danger** - Automated PR checks and comments
- **Pull Panda/Pull Reminders** - Review reminders
- **CodeRabbit** - AI-powered code review
- **Review Board** - Code review tool

### GitHub Features

#### PR Templates
Create `.github/PULL_REQUEST_TEMPLATE.md`:
```markdown
## Description
[Describe your changes]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Checklist
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] CI passing
```

#### Issue Templates
Create `.github/ISSUE_TEMPLATE/bug_report.md` and `feature_request.md`

#### Actions
Use GitHub Actions for:
- Automated testing
- Code quality checks
- Security scanning
- Deployment
- Notifications

#### Labels
Use labels to categorize PRs:
- `bug`, `feature`, `documentation`, `refactor`
- `priority: high`, `priority: medium`, `priority: low`
- `size: small`, `size: medium`, `size: large`
- `needs review`, `changes requested`, `approved`
- `work in progress`, `ready for review`

### Automation Examples

#### Auto-assign Reviewers
```yaml
# .github/auto-assign.yml
reviewers:
  - team/backend-developers
  - team/frontend-developers

numberOfReviewers: 2
```
---

## Continuous Improvement

### Key Metrics
- **Time to first review** and **time to merge**
- **PR size distribution** (aim for small PRs)
- **Defect escape rate** (bugs that passed review)
- **Review participation** across team

### Process Improvement
- **Monthly retrospectives** on what's working
- **Update guidelines** based on learnings
- **Celebrate good work** and learn from mistakes

---

## Additional Resources

### Articles and Guides
- [Google Engineering Practices - Code Review](https://google.github.io/eng-practices/review/)
- [Best Practices for Code Review - SmartBear](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/)
- [GitHub's Pull Request Best Practices](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)
- [The Art of Code Review - Alex Hill](https://www.alexandra-hill.com/2018/06/25/the-art-of-giving-and-receiving-code-reviews/)

### Books
- "Code Complete" by Steve McConnell
- "The Pragmatic Programmer" by Dave Thomas & Andy Hunt
- "Clean Code" by Robert C. Martin
- "Refactoring" by Martin Fowler

### Tools Documentation
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [ESLint Rules](https://eslint.org/docs/rules/)
- [SonarQube](https://www.sonarqube.org/)
- [Codecov](https://about.codecov.io/)

---

## Quick Reference

### Common Scenarios
- **Large PR (>500 lines):** Request split into smaller PRs
- **No tests:** Auto-close after 14 days
- **Stale PR:** Auto-close after 14 days of no response
- **Style issues:** Use automated linting tools
- **Disagreements:** Discuss synchronously, involve tech lead if needed

### Glossary
- **LGTM:** "Looks Good To Me" - Approval
- **NIT:** Minor, non-blocking suggestion
- **BLOCKING:** Must fix before merge
- **WIP:** Work In Progress - Not ready for review

---

*Last Updated: November 24, 2025*
*Version: 1.0*

**Maintained by:** TSN Development Team
**Questions?** Contact the Tech Lead or post in #code-review channel
