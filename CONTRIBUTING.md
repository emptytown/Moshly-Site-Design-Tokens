# Contributing to Moshly Design Tokens

Thank you for contributing to the Moshly Design Tokens! This guide ensures consistency and quality across the project.

## 📋 Table of Contents

- [Getting Started](#getting-started)
- [Git Workflow](#git-workflow)
- [Commit Conventions](#commit-conventions)
- [Pull Requests](#pull-requests)
- [Code Standards](#code-standards)
- [Accessibility Guidelines](#accessibility-guidelines)
- [Testing](#testing)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/emptytown/Moshly-Site-Design-Tokens.git
   cd Moshly-Site-Design-Tokens
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes** and commit following our conventions

4. **Push and create a Pull Request**
   ```bash
   git push origin feature/your-feature-name
   ```

---

## Git Workflow

We use a simplified **Git Flow** model:

```
main (production-ready)
  ↓ (merge PRs here)
develop (integration branch)
  ↓ (create feature branches from here)
feature/*, fix/*, docs/* (your work)
```

### Branch Naming Convention

Use one of these prefixes:

```
feature/component-name          → New features or components
fix/issue-description            → Bug fixes
docs/what-was-updated            → Documentation updates
refactor/what-changed            → Code refactoring
chore/update-description          → Maintenance tasks
```

**Examples:**
- `feature/form-components`
- `fix/button-hover-animation`
- `docs/add-badge-examples`
- `refactor/consolidate-tokens`
- `chore/update-dependencies`

---

## Commit Conventions

We follow **Conventional Commits** for clear, semantic commit messages.

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat:` New feature or component
- `fix:` Bug fix
- `docs:` Documentation only
- `style:` CSS/formatting changes (no logic change)
- `refactor:` Code restructuring
- `test:` Adding/updating tests
- `chore:` Dependencies, config, build tasks

### Scope (Optional)

What part you're changing:

```
feat(buttons): add disabled state styling
fix(colors): correct accent-primary hex value
docs(readme): update usage examples
refactor(spacing): consolidate token definitions
```

### Examples

```bash
git commit -m "feat(buttons): add secondary button variant with hover effects"
git commit -m "fix(cards): correct border color opacity in light mode"
git commit -m "docs(readme): add component usage examples"
git commit -m "refactor(tokens): consolidate color token definitions"
git commit -m "style(nav): improve spacing and alignment"
git commit -m "test(buttons): add button state variations"
```

### Commit Message Guidelines

- Use imperative mood ("add" not "added" or "adds")
- Don't capitalize the first letter
- No period (.) at the end
- Keep subject under 50 characters
- Add detailed body explanation if needed (wrap at 72 chars)

---

## Pull Requests

### Before Submitting a PR

1. **Update from main/develop**
   ```bash
   git fetch origin
   git rebase origin/develop
   ```

2. **Verify your changes**
   - Test in Chrome, Firefox, Safari, and mobile browsers
   - Check accessibility with keyboard navigation
   - Validate CSS syntax
   - Update documentation if needed

3. **Push your branch**
   ```bash
   git push origin your-branch-name
   ```

### PR Title & Description

**Title Format:**
```
[type]: Brief description

Examples:
[feature]: Add form input component
[fix]: Correct button hover animation timing
[docs]: Update README with new examples
```

**Description Template:**
```markdown
## Description
Brief explanation of what this PR does.

## Changes
- List specific changes
- What was added/modified/removed

## Related Issues
Closes #123

## Testing
How to test these changes:
- [ ] Tested in Chrome
- [ ] Tested in Firefox
- [ ] Tested on mobile
- [ ] No console errors

## Checklist
- [ ] Code follows style guide
- [ ] Used existing design tokens (no hard-coded values)
- [ ] Documentation updated
- [ ] No breaking changes
- [ ] Accessible (focus states, contrast, semantic HTML)
```

### PR Review Checklist

Reviewers will verify:

- ✅ **Naming Conventions** — Classes follow BEM pattern (`.component__element--modifier`)
- ✅ **Design Tokens** — Uses existing tokens, no hard-coded values
- ✅ **Consistency** — Follows established patterns and structure
- ✅ **Documentation** — README/comments updated if applicable
- ✅ **No Breaking Changes** — Existing components still work
- ✅ **Accessibility** — Focus states, color contrast, semantic HTML
- ✅ **Responsive** — Works on mobile and desktop
- ✅ **Clean Code** — No unused code, proper formatting
- ✅ **Browser Support** — Works on modern browsers (Chrome 88+, Firefox 85+, Safari 14+)

---

## Code Standards

### CSS Class Naming (BEM)

Use **Block Element Modifier** pattern:

```css
/* Block */
.card { }

/* Element */
.card__header { }
.card__body { }

/* Modifier */
.card--interactive { }
.card__header--large { }
```

**Examples:**
```css
.btn { }
.btn__icon { }
.btn--primary { }
.btn--disabled { }

.nav { }
.nav__inner { }
.nav__links { }
.nav__link { }
.nav__link--active { }
```

### Use Design Tokens

**Always use tokens — never hard-code values:**

```css
/* ✅ Good */
.button {
  padding: var(--space-md) var(--space-lg);
  background: var(--gradient-subtle);
  color: var(--color-text-primary);
  border-radius: var(--radius-pill);
  transition: opacity var(--duration-fast);
}

/* ❌ Bad */
.button {
  padding: 16px 24px;
  background: linear-gradient(135deg, #6B5CFF 0%, #C026D3 100%);
  color: #E6E7EB;
  border-radius: 100px;
  transition: opacity 0.2s;
}
```

### CSS Organization

```css
/* 1. Variables & Imports at top */
:root {
  --my-var: value;
}

/* 2. Base styles */
.component { }

/* 3. Hover/Focus states */
.component:hover { }
.component:focus { }

/* 4. Modifiers */
.component--disabled { }
.component--active { }

/* 5. Responsive (media queries) */
@media (max-width: 768px) {
  .component { }
}
```

### Formatting

Use **Prettier** for consistency:

```json
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "es5",
  "printWidth": 80,
  "tabWidth": 2
}
```

Run before committing:
```bash
npx prettier --write .
```

---

## Accessibility Guidelines

All contributions must meet WCAG 2.1 AA standards:

### Interactive Elements

- ✅ Visible focus state (outline or background change)
- ✅ Keyboard navigation support
- ✅ `aria-label` for icon-only buttons
- ✅ Buttons have `type` attribute

```html
<button type="button" class="btn" aria-label="Close menu">
  <svg aria-hidden="true">...</svg>
</button>
```

### Color Contrast

- ✅ Text ≥ 4.5:1 for level AA
- ✅ Large text (18pt+) ≥ 3:1

Use tools: [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

### Semantic HTML

```html
<!-- ✅ Good -->
<button>Action</button>
<a href="/">Link</a>
<nav>Navigation</nav>

<!-- ❌ Bad -->
<div onclick="action()">Action</div>
<div class="link">Link</div>
<div class="nav">Navigation</div>
```

### Focus States

Every interactive element needs a visible focus state:

```css
.btn:focus-visible {
  outline: 2px solid var(--color-accent-primary);
  outline-offset: 2px;
}
```

---

## Testing

### Visual Testing

Test your changes on:
- Desktop browsers: Chrome, Firefox, Safari, Edge
- Mobile browsers: iOS Safari, Chrome Mobile, Samsung Browser
- Screen sizes: 320px, 768px, 1024px, 1440px

### Accessibility Testing

- Use keyboard only (Tab, Enter, Escape, Arrow keys)
- Test with screen reader (VoiceOver on Mac, NVDA on Windows)
- Check color contrast with [WebAIM](https://webaim.org/resources/contrastchecker/)
- Validate HTML with [W3C Validator](https://validator.w3.org/)

### Browser DevTools

- Check for console errors/warnings
- Verify no layout shift or flashing
- Inspect computed styles match intentions

---

## Questions or Issues?

- Open an [Issue](../../issues) for bugs or questions
- Start a [Discussion](../../discussions) for ideas
- Reach out to the maintainers

---

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn and grow
- Report issues professionally

Thank you for making Moshly Design Tokens better! 🎨
