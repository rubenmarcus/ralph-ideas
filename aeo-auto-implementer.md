# aeo-starter — AI Discoverability CLI

Build a standalone CLI tool called `aeo-starter` that scans any codebase, detects the framework, and auto-implements Answer Engine Optimization so AI crawlers can discover and cite the site.

## Overview

`aeo-starter` is a Node.js CLI tool that makes any website discoverable by AI answer engines. It has two modes:

**Audit mode** — Point it at a live URL, get an AEO readiness score:
```bash
npx aeo-starter audit https://example.com
```

**Implement mode** — Point it at a local codebase, it detects the stack and generates all AEO files:
```bash
npx aeo-starter implement ./my-project
```

It reads `package.json` to detect the framework (Next.js, Nuxt, Astro, Remix, SvelteKit, Express, Hono, Fastify, static HTML), scans existing routes and pages, analyzes content, and generates framework-native code for `robots.txt`, `llms.txt`, sitemaps, structured data, bot detection middleware, and markdown endpoints.

Unlike the ralph-templates AEO/SEO specs (which add AEO to a project ralph is already building), `aeo-starter` is a finished product — a CLI tool anyone can `npx` against their existing codebase.

## Features

- Two modes: `audit` (score any URL) and `implement` (generate code into a codebase)
- Framework auto-detection from `package.json` (Next.js, Nuxt, Astro, Remix, SvelteKit, Express, Hono, Fastify, static)
- Route scanner that discovers all pages from the project's file structure
- Content analyzer that extracts titles, descriptions, and headings from existing pages
- Generates `robots.txt` with AI crawler directives
- Generates `llms.txt` and `llms-full.txt` auto-populated from scanned content
- Generates AI-optimized sitemap
- Generates JSON-LD structured data templates per content type
- Generates bot detection middleware
- Generates markdown endpoints for LLM consumption
- AEO audit engine scoring 0-100 with actionable recommendations
- Dry-run mode — shows what it would generate before writing files
- Non-destructive — generates new files, never modifies existing ones unless told to

## Tasks

### Task 1: CLI Foundation

- [ ] Initialize TypeScript project
- [ ] Set up Commander.js with `audit` and `implement` subcommands
- [ ] Add flags: `--framework` (override auto-detect), `--dry-run`, `--output-format` (table, json)
- [ ] Add `--help` with usage examples
- [ ] Configure as npm bin entry (`aeo-starter`)
- [ ] Set up ESLint, Prettier, Vitest

### Task 2: Framework Detector

- [ ] Read `package.json` dependencies to identify framework
- [ ] Support: next, nuxt, astro, @remix-run/*, @sveltejs/kit, express, hono, fastify, static HTML
- [ ] Detect TypeScript vs JavaScript (tsconfig.json presence)
- [ ] Detect router variant (Next.js App Router vs Pages Router, Nuxt app/ vs pages/)
- [ ] Return: `{ framework, router, language, packageManager }`
- [ ] Write tests for each framework

### Task 3: Route Scanner

- [ ] Scan file structure to discover all routes/pages per framework
- [ ] Next.js App Router: `app/**/page.{tsx,jsx}`
- [ ] Next.js Pages Router: `pages/**/*.{tsx,jsx}`
- [ ] Nuxt: `pages/**/*.vue`
- [ ] Astro: `src/pages/**/*.astro`
- [ ] Remix: `app/routes/**`
- [ ] SvelteKit: `src/routes/**/+page.svelte`
- [ ] Express/Hono/Fastify: parse route definitions from source files
- [ ] Static: glob `**/*.html`
- [ ] Return page list with paths and content type hints
- [ ] Write tests

### Task 4: Content Analyzer

- [ ] Parse pages to extract titles, meta descriptions, headings, key content
- [ ] Detect existing robots.txt, sitemap.xml, structured data
- [ ] Classify pages by type (blog, product, docs, landing) from URL patterns
- [ ] Build content map for llms.txt auto-population
- [ ] Write tests

### Task 5: Audit Engine

- [ ] Fetch live URL and check: robots.txt AI directives, llms.txt presence and validity, JSON-LD on pages, SSR (content in HTML without JS), sitemap existence
- [ ] Score each check (pass/warn/fail)
- [ ] Compute overall 0-100 score
- [ ] Generate prioritized recommendations (critical, warning, info)
- [ ] Render as terminal table with colors
- [ ] Write tests

### Task 6: Code Generator — robots.txt

- [ ] Generate robots.txt content with AI crawler directives
- [ ] Output as framework-native route (Next.js `app/robots.txt/route.ts`, Nuxt server route, Astro endpoint, Express middleware, or static file)
- [ ] Write tests

### Task 7: Code Generator — llms.txt

- [ ] Generate llms.txt from scanned content map (auto-populate sections from discovered pages)
- [ ] Generate llms-full.txt with comprehensive documentation
- [ ] Output as framework-native route
- [ ] Write tests

### Task 8: Code Generator — Sitemap and Structured Data

- [ ] Generate AI-optimized sitemap from scanned routes with priority scoring
- [ ] Generate JSON-LD helper and templates per discovered content type
- [ ] Output as framework-native code
- [ ] Write tests

### Task 9: Code Generator — Bot Detection and Markdown Endpoints

- [ ] Generate `isAIBot(userAgent)` utility
- [ ] Generate bot detection middleware for detected framework
- [ ] Generate markdown endpoint middleware/routes
- [ ] Write tests

### Task 10: Implement Orchestrator

- [ ] Wire together: detect → scan → analyze → generate
- [ ] In dry-run mode: show file list and preview, don't write
- [ ] In normal mode: generate files, print summary of what was created
- [ ] Never overwrite existing files (skip with warning)
- [ ] Print next steps (install deps, restart server, verify endpoints)
- [ ] Write integration tests

## Tech Stack

- TypeScript
- Commander.js (CLI)
- Zod (config validation)
- Cheerio (HTML parsing)
- Unified / Remark (markdown processing)
- xml2js (XML generation)
- glob (file scanning)
- chalk (terminal colors)
- ora (spinners)
- node-fetch (audit mode)
- Vitest (testing)

## Files to Create

- `src/cli.ts`
- `src/commands/audit.ts`
- `src/commands/implement.ts`
- `src/detector/framework.ts`
- `src/detector/routes.ts`
- `src/analyzer/content.ts`
- `src/analyzer/existing-aeo.ts`
- `src/audit/index.ts`
- `src/audit/checks.ts`
- `src/audit/scorer.ts`
- `src/generators/robots.ts`
- `src/generators/llms-txt.ts`
- `src/generators/sitemap.ts`
- `src/generators/structured-data.ts`
- `src/generators/bot-detector.ts`
- `src/generators/markdown.ts`
- `src/frameworks/nextjs.ts`
- `src/frameworks/nuxt.ts`
- `src/frameworks/astro.ts`
- `src/frameworks/remix.ts`
- `src/frameworks/sveltekit.ts`
- `src/frameworks/express.ts`
- `src/frameworks/static.ts`
- `src/utils/ai-bots.ts`
- `src/utils/config.ts`
- `tests/detector.test.ts`
- `tests/scanner.test.ts`
- `tests/audit.test.ts`
- `tests/generators.test.ts`
- `tests/integration.test.ts`
- `package.json`
- `tsconfig.json`
- `.env.example`
- `README.md`

## Usage

```bash
# Audit a live site
npx aeo-starter audit https://example.com

# Audit with JSON output
npx aeo-starter audit https://example.com --output-format json

# Implement AEO into a project (dry-run first)
npx aeo-starter implement ./my-nextjs-app --dry-run

# Implement AEO (generates files)
npx aeo-starter implement ./my-nextjs-app

# Override framework detection
npx aeo-starter implement ./my-project --framework express
```

## Labels

`P1`, `templates`, `automation`, `web-dev`, `seo`

## Related

- [ralph-templates: AEO Toolkit](https://github.com/rubenmarcus/ralph-templates) — Drop-in AEO for projects ralph is building
- [ralph-templates: SEO Toolkit](https://github.com/rubenmarcus/ralph-templates) — Companion SEO template
- [llmstxt.org](https://llmstxt.org/) — llms.txt specification
- [Conductor AI Crawlability](https://www.conductor.com/academy/ai-crawlability/) — AI crawler research
- [Firecrawl](https://github.com/firecrawl/firecrawl) — How AI crawlers consume web content
