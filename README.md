# Web Quality Skills

An (unofficial) comprehensive collection of [Agent Skills](https://agentskills.io/) for optimizing web projects based on [Google Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) guidelines and Core Web Vitals best practices.

**Stack-agnostic.** Works with any framework: React, Vue, Angular, Svelte, Next.js, Nuxt, Astro, plain HTML, and more.

## Why web quality skills?

While interface guidelines tell you *what* to build, Web Quality Skills tell you *how* to build it performantly, accessibly, and optimally for search engines. These skills encode the collective wisdom from:

- **150+ Lighthouse audits** across Performance, Accessibility, SEO, and Best Practices
- **Core Web Vitals** optimization patterns (LCP, INP, CLS)
- **Real-world performance engineering** experience
- **WCAG 2.1** accessibility standards
- **Modern SEO** requirements

## Available skills

| Skill | Description | Use when |
|-------|-------------|----------|
| **[web-quality-skill](#web-quality-skill)** | Comprehensive quality review covering performance, accessibility, SEO, and best practices | "Audit my site", "Optimize performance", "Improve accessibility", "Fix SEO", "Security audit" |

## Quick start

### Installation

add-skill is a powerful CLI tool that lets you install agent skills onto your coding agents from git repositories. Whether you're using OpenCode, Claude Code, Codex, or Cursor, the add-skill tool makes it simple to extend your agent's capabilities with specialized instruction sets. Use add-skill to automate release notes, create pull requests, integrate with external tools, and more. Simply run npx add-skill to get started.

```bash
npx skills add addyosmani/web-quality-skills
```

or

```
npx add-skill addyosmani/web-quality-skills
```

Or manually:

```bash
cp -r skills/* ~/.claude/skills/
```

#### claude.ai

Add skills to your project knowledge or paste the SKILL.md contents into your conversation.

### Usage

Skills activate automatically when your request matches their description. Examples:

```
Audit this page for web quality issues
```

```
Optimize performance and fix Core Web Vitals
```

```
Review accessibility and suggest improvements
```

```
Make this SEO-ready
```

## Skill details

### web-quality-skill

A single comprehensive skill covering all web quality areas. The main `SKILL.md` provides an audit overview, with detailed references for each area.

**Trigger phrases:** "audit my site", "quality review", "lighthouse audit", "optimize performance", "speed up", "Core Web Vitals", "LCP", "INP", "CLS", "accessibility", "a11y", "WCAG", "SEO", "meta tags", "best practices", "security audit"

**What it checks:**
- All Core Web Vitals metrics (LCP, INP, CLS)
- 50+ performance patterns
- 40+ accessibility rules (WCAG 2.1)
- 30+ SEO requirements
- 20+ security/best practice patterns

**Reference guides:**
- `skills/performance.md` — Loading speed, runtime efficiency, resource optimization
- `skills/core-web-vitals.md` — LCP, INP, CLS specific optimizations
- `skills/accessibility.md` — WCAG compliance, screen reader support, keyboard navigation
- `skills/seo.md` — Search engine optimization, crawlability, structured data
- `skills/best-practices.md` — Security, modern APIs, code quality patterns

## Thresholds reference

### Core Web Vitals

| Metric | Good | Needs improvement | Poor |
|--------|------|-------------------|------|
| LCP | ≤ 2.5s | 2.5s – 4.0s | > 4.0s |
| INP | ≤ 200ms | 200ms – 500ms | > 500ms |
| CLS | ≤ 0.1 | 0.1 – 0.25 | > 0.25 |

### Performance budget recommendations

| Resource type | Budget |
|---------------|--------|
| Total page weight | < 1.5 MB |
| JavaScript | < 300 KB (compressed) |
| CSS | < 100 KB (compressed) |
| Images | < 500 KB total above-fold |
| Fonts | < 100 KB |
| Third-party | < 200 KB |

### Lighthouse score targets

| Category | Target score |
|----------|--------------|
| Performance | ≥ 90 |
| Accessibility | 100 |
| Best Practices | ≥ 95 |
| SEO | ≥ 95 |

## Framework-specific notes

These skills are framework-agnostic, but some common patterns:

**React/Next.js:** Use `next/image`, `React.lazy()`, `Suspense`, `useCallback`/`useMemo` for INP  
**Vue/Nuxt:** Use `nuxt/image`, async components, `v-once`, computed properties  
**Svelte/SvelteKit:** Use `{#await}`, `svelte:image`, reactive statements  
**Astro:** Use `<Image>`, partial hydration, view transitions  
**Static HTML:** Use native lazy loading, `<picture>`, preconnect hints

## Contributing

Contributions welcome! Please follow the [Agent Skills specification](https://agentskills.io/specification).

1. Fork the repository
2. Edit `skills/web-quality-skill/SKILL.md` or files in `skills/`
3. Keep individual files under 500 lines
4. Include practical examples and patterns
5. Submit a pull request

## Resources

- [Google Lighthouse Documentation](https://developer.chrome.com/docs/lighthouse/)
- [web.dev Learn Performance](https://web.dev/learn/performance/)
- [Core Web Vitals](https://web.dev/articles/vitals)
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [Agent Skills Specification](https://agentskills.io/specification)

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with insights from the Chrome DevTools team, web performance experts, and accessibility advocates to help developers create high-quality web experiences.
