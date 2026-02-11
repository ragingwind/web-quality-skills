# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project summary

Web Quality Skills is a collection of Agent Skills for optimizing web projects based on Google Lighthouse guidelines and Core Web Vitals. The skills are framework-agnostic and follow the [Agent Skills specification](https://agentskills.io/specification).

## Quick reference

### Available skills

| Skill | Location | Triggers |
|-------|----------|----------|
| web-quality-skill | `skills/web-quality-skill/` | "audit", "quality review", "lighthouse", "performance", "accessibility", "SEO", "best practices", "Core Web Vitals" |

### Key thresholds

**Core Web Vitals (Good):**
- LCP ≤ 2.5s
- INP ≤ 200ms  
- CLS ≤ 0.1

**Performance Budgets:**
- Total: < 1.5 MB
- JS: < 300 KB
- CSS: < 100 KB

**Lighthouse Targets:**
- Performance: ≥ 90
- Accessibility: 100
- Best Practices: ≥ 95
- SEO: ≥ 95

## Common tasks

### Updating guidelines

1. Edit `skills/web-quality-skill/SKILL.md` for the main audit index
2. Edit files in `skills/web-quality-skill/skills/` for specific areas
3. Keep individual files under 500 lines
4. Update version in frontmatter

### Running tests

```bash
# Validate skill format
npx skills-ref validate skills/

# Lint markdown
npx markdownlint skills/**/*.md
```

## Code style

- Use kebab-case for directories and files
- YAML frontmatter required on all SKILL.md files
- Markdown follows standard formatting
- Code examples should show ❌ bad and ✅ good patterns
- Include specific values/thresholds where applicable

## Dependencies

This project has no runtime dependencies. Skills are pure markdown with optional shell scripts.

For development:
- Node.js 18+ (for validation tools)
- skills-ref (optional, for validation)
