# Advertorial Production Pipeline — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Node.js CLI tool that ingests a markdown copy brief + reference URL and autonomously produces a fully-designed, image-populated advertorial HTML page deployed live to Vercel.

**Architecture:** A single orchestrator (`run.js`) coordinates 7 sequential pipeline steps, each in its own module under `steps/`. A JSON state file in the output directory persists every step's output to disk so any failed or interrupted run can resume without re-running earlier work. Claude Sonnet 4.6 drives steps 1–4 via raw `fetch`; Google Imagen 4 (with Nano Banana Pro fallback) drives step 5 via raw `fetch`; Vercel CLI drives step 7 via `child_process.execSync`. Zero npm dependencies in the project directory.

**Tech Stack:** Node.js 20+ (native `fetch`, `node:fs`, `node:crypto`, `node:test`, `node:assert`, `node:child_process`), Claude Sonnet 4.6 API (raw HTTP), Google Imagen 4 / Nano Banana Pro API (raw HTTP), Vercel CLI (global install)

---

## File Structure

```
advertorial-production/
├── run.js                           # CLI entry + orchestrator
├── lib/
│   ├── state.js                     # Read/write pipeline state to disk
│   ├── claude.js                    # Raw fetch wrapper for Anthropic Messages API
│   ├── imagen.js                    # Raw fetch wrapper for Google Imagen API
│   └── scraper.js                   # Raw fetch for URL HTML + header extraction
├── steps/
│   ├── 01-design-forensics.js       # Fetch URL, send HTML to Claude, return design-spec.json
│   ├── 02-copy-mapping.js           # Parse markdown, map to design sections, return copy-map.json
│   ├── 03-html-generation.js        # Claude generates full HTML with GENERATE: placeholders
│   ├── 04-image-prompts.js          # Claude generates per-slot prompts; generates inline SVGs
│   ├── 05-image-generation.js       # Iterates slots, calls imagen.js, writes JPEGs
│   ├── 06-assembly.js               # Replaces GENERATE: placeholders with image paths/SVG
│   └── 07-deployment.js            # vercel --yes in output dir, parses + returns live URL
├── tests/
│   ├── fixtures/
│   │   ├── design-spec.json         # Canonical mock design spec used across tests
│   │   ├── copy-map.json            # Canonical mock copy map used across tests
│   │   └── image-prompts.json       # Canonical mock image prompts used across tests
│   ├── lib/
│   │   ├── state.test.js
│   │   ├── claude.test.js
│   │   ├── imagen.test.js
│   │   └── scraper.test.js
│   └── steps/
│       ├── 01-design-forensics.test.js
│       ├── 02-copy-mapping.test.js
│       ├── 03-html-generation.test.js
│       ├── 04-image-prompts.test.js
│       ├── 05-image-generation.test.js
│       ├── 06-assembly.test.js
│       └── 07-deployment.test.js
└── output/                          # Git-ignored; one subdirectory per run
    └── <run-id>/
        ├── state.json               # Pipeline state + step outputs
        ├── design-spec.json
        ├── copy-map.json
        ├── advertorial.html
        ├── image-prompts.json
        ├── advertorial_images/
        │   ├── hero-image.jpg
        │   └── ...
        └── vercel.json
```

---

## Data Formats (Interfaces Between Steps)

### `design-spec.json`

```json
{
  "colors": {
    "primary": "#2563eb",
    "secondary": "#f59e0b",
    "background": "#ffffff",
    "surface": "#f8fafc",
    "text": "#1e293b",
    "textMuted": "#64748b",
    "accent": "#dc2626"
  },
  "typography": {
    "headingFont": "Georgia, serif",
    "bodyFont": "Inter, sans-serif",
    "h1": { "size": "48px", "weight": "700", "lineHeight": "1.2" },
    "h2": { "size": "36px", "weight": "700", "lineHeight": "1.3" },
    "h3": { "size": "24px", "weight": "600", "lineHeight": "1.4" },
    "body": { "size": "18px", "weight": "400", "lineHeight": "1.6" },
    "small": { "size": "14px", "weight": "400" }
  },
  "layout": {
    "maxWidth": "800px",
    "contentPadding": "20px",
    "sectionPadding": "60px 20px"
  },
  "borderRadius": { "small": "4px", "medium": "8px", "large": "16px" },
  "shadows": { "card": "0 2px 8px rgba(0,0,0,0.08)", "button": "none" },
  "components": {
    "ctaButton": {
      "background": "#ff6b00", "color": "#ffffff",
      "borderRadius": "4px", "padding": "16px 32px",
      "fontSize": "20px", "fontWeight": "700", "textTransform": "uppercase"
    },
    "testimonialCard": {
      "background": "#f8fafc", "borderRadius": "8px",
      "padding": "24px", "border": "1px solid #e2e8f0"
    },
    "calloutBox": {
      "background": "#fff7ed", "border": "2px solid #f59e0b",
      "borderRadius": "8px", "padding": "24px"
    }
  },
  "sections": ["hero", "problem", "solution", "ingredients", "testimonials", "guarantee", "cta", "footer"],
  "layoutPattern": "single-column"
}
```

### `copy-map.json`

```json
{
  "sections": [
    {
      "id": "hero",
      "designSection": "hero",
      "headline": "Doctors Are Shocked By This Simple Fix...",
      "subheadline": "New discovery reverses joint pain in 7 days",
      "body": [],
      "bullets": [],
      "cta": { "text": "Get 50% Off Today", "subtext": "Limited time offer" },
      "testimonials": [],
      "stats": [],
      "imageSlots": [
        {
          "id": "hero-image",
          "type": "lifestyle",
          "aspectRatio": "16:9",
          "context": "Happy senior couple walking pain-free on a beach at golden hour",
          "placement": "hero section background or feature image"
        }
      ]
    },
    {
      "id": "testimonials",
      "designSection": "testimonials",
      "headline": "What Our Customers Say",
      "subheadline": "",
      "body": [],
      "bullets": [],
      "cta": null,
      "testimonials": [
        { "quote": "I can finally walk my dog again!", "author": "Mary K., 67", "rating": 5 }
      ],
      "stats": [],
      "imageSlots": [
        {
          "id": "testimonial-1-photo",
          "type": "portrait",
          "aspectRatio": "1:1",
          "context": "Friendly senior woman smiling, casual clothing, natural light",
          "placement": "next to testimonial quote"
        }
      ]
    }
  ]
}
```

### `image-prompts.json`

```json
{
  "slots": [
    {
      "id": "hero-image",
      "type": "photo",
      "aspectRatio": "16:9",
      "prompt": "Professional lifestyle photography, happy senior couple in their 60s walking hand-in-hand on a sunny beach at golden hour, warm tones, soft bokeh background, commercial photography style, natural light, ultra realistic",
      "negativePrompt": "blurry, text, watermark, cartoon, illustration, stock photo watermark",
      "outputFile": "advertorial_images/hero-image.jpg"
    },
    {
      "id": "trust-badge-fda",
      "type": "svg",
      "svgContent": "<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 120'><circle cx='60' cy='60' r='55' fill='#1a56db' stroke='#fff' stroke-width='4'/><text x='60' y='50' text-anchor='middle' fill='white' font-size='14' font-weight='bold'>FDA</text><text x='60' y='70' text-anchor='middle' fill='white' font-size='10'>REGISTERED</text></svg>",
      "outputFile": null
    }
  ]
}
```

---

## CLI Interface

```bash
# Standard run
node run.js --copy ./brief.md --reference https://example.com/advertorial

# Force fresh run (ignore existing state)
node run.js --copy ./brief.md --reference https://example.com/advertorial --force

# Run ID is deterministic: sha256(referenceUrl + copyContent).slice(0,8)
# Re-running the same inputs automatically resumes from last completed step
```

Output directory: `output/<run-id>/` (e.g., `output/a3f2b19c/`)

---

## Technical Risks & Gotchas

1. **Reference URL blocking scrapers:** Some sites return 403 or redirect to CAPTCHA. Mitigation: spoof a real browser User-Agent in scraper; if fetch fails, exit with clear message asking user to provide the HTML manually.

2. **Claude context window for large HTML:** A reference page's HTML can exceed 200KB. Claude Sonnet 4.6 supports 200K token context. Pass only the `<style>`, `<head>`, and the first 50KB of `<body>` if the HTML exceeds 100KB (strip script tags first).

3. **Claude returning markdown fences around HTML/JSON:** Step implementations must strip ` ```html `, ` ```json ` fences and trim whitespace before parsing or saving.

4. **Imagen 4 quota limits:** Free tier is rate-limited. The 2s delay between calls (enforced in `imagen.js`) handles this. If quota exceeded, log the slot ID and continue — partial image generation is acceptable; assembly will leave unfilled `src="GENERATE:..."` attributes visible for debug.

5. **Nano Banana Pro response schema:** The fallback model uses `generateContent` endpoint. Image data is in `candidates[0].content.parts[n].inlineData.data`. The `parts` array may contain both text and image parts — find the part where `inlineData` exists.

6. **Vercel CLI requires project name:** `vercel --yes` in a new directory will prompt for project name even with `--yes`. Workaround: write a `vercel.json` with `{ "name": "advertorial-<run-id>" }` to the output directory before deploying.

7. **Image paths in HTML relative to deployment root:** After Vercel deploy, `advertorial_images/hero-image.jpg` must be served correctly. The output directory will be deployed as the project root, so relative paths work as-is.

8. **`node:test` glob syntax:** `node --test 'tests/**/*.test.js'` may not expand glob on some shells. Use `node --test --test-reporter=spec tests/lib/*.test.js tests/steps/*.test.js` explicitly in npm scripts.

---

## Build Sequence

Tasks are ordered for incremental, testable delivery:

1. Project scaffold + env validation
2. State manager (pure I/O, no external deps — easiest to TDD)
3. Claude wrapper (mock-friendly)
4. Scraper (mock-friendly)
5. Step 1 — Design Forensics (first Claude integration)
6. Step 2 — Copy Mapping
7. Step 3 — HTML Generation (longest Claude output)
8. Step 4 — Image Prompts + SVG
9. Imagen wrapper
10. Step 5 — Image Generation
11. Step 6 — Assembly
12. Step 7 — Deployment
13. Orchestrator wiring (run.js final form)
14. End-to-end smoke test

---

## Task 1: Project Scaffold + Env Validation

**Files:**
- Create: `run.js` (skeleton + arg parsing only)
- Create: `output/.gitkeep`
- Create: `.gitignore`

- [ ] **Step 1: Create `.gitignore`**

```
output/
.env
node_modules/
```

- [ ] **Step 2: Create `run.js` skeleton**

```javascript
// run.js
import { createHash } from 'node:crypto';
import { readFileSync, existsSync, mkdirSync } from 'node:fs';
import { resolve } from 'node:path';

function parseArgs(argv) {
  const args = {};
  for (let i = 2; i < argv.length; i++) {
    if (argv[i] === '--copy') args.copy = argv[++i];
    else if (argv[i] === '--reference') args.reference = argv[++i];
    else if (argv[i] === '--force') args.force = true;
  }
  return args;
}

function validateEnv() {
  const missing = ['ANTHROPIC_API_KEY', 'GEMINI_API_KEY'].filter(k => !process.env[k]);
  if (missing.length) {
    console.error(`Missing env vars: ${missing.join(', ')}`);
    process.exit(1);
  }
}

function getRunId(referenceUrl, copyContent) {
  return createHash('sha256')
    .update(referenceUrl + copyContent)
    .digest('hex')
    .slice(0, 8);
}

async function main() {
  const args = parseArgs(process.argv);
  if (!args.copy || !args.reference) {
    console.error('Usage: node run.js --copy <file.md> --reference <url>');
    process.exit(1);
  }

  validateEnv();

  const copyPath = resolve(args.copy);
  if (!existsSync(copyPath)) {
    console.error(`Copy file not found: ${copyPath}`);
    process.exit(1);
  }

  const copyContent = readFileSync(copyPath, 'utf8');
  const runId = getRunId(args.reference, copyContent);
  const outputDir = resolve(`output/${runId}`);

  mkdirSync(outputDir, { recursive: true });
  mkdirSync(`${outputDir}/advertorial_images`, { recursive: true });

  console.log(`\n🚀 Advertorial Pipeline`);
  console.log(`   Run ID:     ${runId}`);
  console.log(`   Output dir: ${outputDir}`);
  console.log(`   Reference:  ${args.reference}\n`);

  // Steps wired in Task 13
}

main().catch(err => { console.error(err.message); process.exit(1); });
```

- [ ] **Step 3: Create `output/.gitkeep`**

```bash
touch output/.gitkeep
```

- [ ] **Step 4: Verify script runs without error**

```bash
node run.js --copy nonexistent.md --reference https://example.com
```

Expected output: `Copy file not found: /path/to/nonexistent.md`

- [ ] **Step 5: Commit**

```bash
git add run.js .gitignore output/.gitkeep
git commit -m "feat: project scaffold with CLI arg parsing and env validation"
```

---

## Task 2: State Manager

**Files:**
- Create: `lib/state.js`
- Create: `tests/lib/state.test.js`

- [ ] **Step 1: Write the failing test**

```javascript
// tests/lib/state.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdirSync, rmSync, existsSync } from 'node:fs';
import { createState } from '../../lib/state.js';

const TMP = '/tmp/advertorial-test-state';

test('marks step as done and retrieves data', () => {
  mkdirSync(TMP, { recursive: true });
  const state = createState(TMP);
  assert.equal(state.isStepDone('step1'), false);
  state.markStepDone('step1', { foo: 'bar' });
  assert.equal(state.isStepDone('step1'), true);
  assert.deepEqual(state.getStepData('step1'), { foo: 'bar' });
  rmSync(TMP, { recursive: true });
});

test('persists state to disk and reloads on re-create', () => {
  mkdirSync(TMP, { recursive: true });
  const state1 = createState(TMP);
  state1.markStepDone('step1', { result: 42 });

  const state2 = createState(TMP);
  assert.equal(state2.isStepDone('step1'), true);
  assert.deepEqual(state2.getStepData('step1'), { result: 42 });
  rmSync(TMP, { recursive: true });
});

test('clearStep removes a step from state', () => {
  mkdirSync(TMP, { recursive: true });
  const state = createState(TMP);
  state.markStepDone('step1', { x: 1 });
  state.clearStep('step1');
  assert.equal(state.isStepDone('step1'), false);
  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
node --test tests/lib/state.test.js
```

Expected: `ERR_MODULE_NOT_FOUND` or similar (file doesn't exist yet)

- [ ] **Step 3: Implement `lib/state.js`**

```javascript
// lib/state.js
import { readFileSync, writeFileSync, existsSync } from 'node:fs';
import { join } from 'node:path';

export function createState(outputDir) {
  const statePath = join(outputDir, 'state.json');

  function load() {
    if (!existsSync(statePath)) return {};
    return JSON.parse(readFileSync(statePath, 'utf8'));
  }

  function save(data) {
    writeFileSync(statePath, JSON.stringify(data, null, 2));
  }

  return {
    isStepDone(step) {
      return Boolean(load()[step]?.done);
    },
    markStepDone(step, data) {
      const current = load();
      current[step] = { done: true, data };
      save(current);
    },
    getStepData(step) {
      return load()[step]?.data ?? null;
    },
    clearStep(step) {
      const current = load();
      delete current[step];
      save(current);
    }
  };
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
node --test tests/lib/state.test.js
```

Expected:
```
✓ marks step as done and retrieves data (Xms)
✓ persists state to disk and reloads on re-create (Xms)
✓ clearStep removes a step from state (Xms)
ℹ tests 3
ℹ pass 3
```

- [ ] **Step 5: Commit**

```bash
git add lib/state.js tests/lib/state.test.js
git commit -m "feat: state manager with disk persistence and step tracking"
```

---

## Task 3: Claude API Wrapper

**Files:**
- Create: `lib/claude.js`
- Create: `tests/lib/claude.test.js`

- [ ] **Step 1: Write the failing test**

```javascript
// tests/lib/claude.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { callClaude } from '../../lib/claude.js';

test('callClaude returns text from successful API response', async () => {
  const orig = global.fetch;
  global.fetch = async (_url, opts) => {
    const body = JSON.parse(opts.body);
    assert.equal(body.model, 'claude-sonnet-4-6');
    assert.equal(body.system, 'You are helpful');
    return {
      ok: true,
      json: async () => ({ content: [{ type: 'text', text: 'Hello world' }] })
    };
  };
  const result = await callClaude('You are helpful', 'Say hi', 1024);
  assert.equal(result, 'Hello world');
  global.fetch = orig;
});

test('callClaude throws on non-OK HTTP status', async () => {
  const orig = global.fetch;
  global.fetch = async () => ({
    ok: false,
    status: 529,
    json: async () => ({ error: { message: 'Overloaded' } })
  });
  await assert.rejects(
    () => callClaude('sys', 'user'),
    (err) => {
      assert.match(err.message, /529/);
      assert.match(err.message, /Overloaded/);
      return true;
    }
  );
  global.fetch = orig;
});

test('callClaude sends ANTHROPIC_API_KEY header', async () => {
  process.env.ANTHROPIC_API_KEY = 'test-key-123';
  const orig = global.fetch;
  let capturedHeaders;
  global.fetch = async (_url, opts) => {
    capturedHeaders = opts.headers;
    return { ok: true, json: async () => ({ content: [{ type: 'text', text: 'ok' }] }) };
  };
  await callClaude('sys', 'user');
  assert.equal(capturedHeaders['x-api-key'], 'test-key-123');
  global.fetch = orig;
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
node --test tests/lib/claude.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 3: Implement `lib/claude.js`**

```javascript
// lib/claude.js
const API_URL = 'https://api.anthropic.com/v1/messages';
const MODEL = 'claude-sonnet-4-6';

export async function callClaude(systemPrompt, userMessage, maxTokens = 8192) {
  const response = await fetch(API_URL, {
    method: 'POST',
    headers: {
      'x-api-key': process.env.ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01',
      'content-type': 'application/json'
    },
    body: JSON.stringify({
      model: MODEL,
      max_tokens: maxTokens,
      system: systemPrompt,
      messages: [{ role: 'user', content: userMessage }]
    })
  });

  if (!response.ok) {
    const err = await response.json();
    throw new Error(`Claude API ${response.status}: ${err.error?.message ?? 'Unknown error'}`);
  }

  const data = await response.json();
  return data.content[0].text;
}

export function extractJson(text) {
  const fenceMatch = text.match(/```(?:json)?\s*([\s\S]*?)```/);
  const raw = fenceMatch ? fenceMatch[1] : text;
  return JSON.parse(raw.trim());
}
```

Note: `extractJson` strips markdown code fences before `JSON.parse`. Used by steps 1, 2, 4 where Claude may wrap output in fences.

- [ ] **Step 4: Run test to verify it passes**

```bash
node --test tests/lib/claude.test.js
```

Expected:
```
✓ callClaude returns text from successful API response (Xms)
✓ callClaude throws on non-OK HTTP status (Xms)
✓ callClaude sends ANTHROPIC_API_KEY header (Xms)
```

- [ ] **Step 5: Commit**

```bash
git add lib/claude.js tests/lib/claude.test.js
git commit -m "feat: Claude API wrapper with extractJson fence stripper"
```

---

## Task 4: HTTP Scraper

**Files:**
- Create: `lib/scraper.js`
- Create: `tests/lib/scraper.test.js`

- [ ] **Step 1: Write the failing test**

```javascript
// tests/lib/scraper.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { fetchPageHtml } from '../../lib/scraper.js';

test('fetchPageHtml returns html string on 200', async () => {
  const orig = global.fetch;
  global.fetch = async (url, opts) => {
    assert.match(opts.headers['User-Agent'], /Mozilla/);
    return {
      ok: true,
      text: async () => '<html><body>Hello</body></html>'
    };
  };
  const html = await fetchPageHtml('https://example.com');
  assert.equal(html, '<html><body>Hello</body></html>');
  global.fetch = orig;
});

test('fetchPageHtml throws on non-200 response', async () => {
  const orig = global.fetch;
  global.fetch = async () => ({ ok: false, status: 403 });
  await assert.rejects(
    () => fetchPageHtml('https://example.com'),
    (err) => { assert.match(err.message, /403/); return true; }
  );
  global.fetch = orig;
});

test('truncateHtml strips script tags and limits body size', async () => {
  const { truncateHtml } = await import('../../lib/scraper.js');
  const html = '<html><head><style>body{color:red}</style></head><body>' +
    '<script>alert(1)</script><p>' + 'x'.repeat(200000) + '</p></body></html>';
  const result = truncateHtml(html);
  assert.doesNotMatch(result, /<script/);
  assert.ok(result.length < 120000, `Expected <120000 chars, got ${result.length}`);
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
node --test tests/lib/scraper.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 3: Implement `lib/scraper.js`**

```javascript
// lib/scraper.js
const UA = 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36';
const BODY_CHAR_LIMIT = 100_000;

export async function fetchPageHtml(url) {
  const response = await fetch(url, {
    headers: {
      'User-Agent': UA,
      'Accept': 'text/html,application/xhtml+xml',
      'Accept-Language': 'en-US,en;q=0.9'
    }
  });
  if (!response.ok) {
    throw new Error(`Scraper: HTTP ${response.status} for ${url}`);
  }
  return response.text();
}

export function truncateHtml(html) {
  // Remove all script tags and their content
  let clean = html.replace(/<script[\s\S]*?<\/script>/gi, '');
  // Keep head (for styles/fonts) + truncated body
  const headMatch = clean.match(/<head[\s\S]*?<\/head>/i);
  const bodyMatch = clean.match(/<body[\s\S]*?<\/body>/i);
  const head = headMatch ? headMatch[0] : '';
  const body = bodyMatch ? bodyMatch[0].slice(0, BODY_CHAR_LIMIT) : clean.slice(0, BODY_CHAR_LIMIT);
  return `<html>${head}${body}</html>`;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
node --test tests/lib/scraper.test.js
```

Expected: 3 tests pass

- [ ] **Step 5: Commit**

```bash
git add lib/scraper.js tests/lib/scraper.test.js
git commit -m "feat: HTTP scraper with script-strip and body truncation"
```

---

## Task 5: Step 1 — Design Forensics

**Files:**
- Create: `steps/01-design-forensics.js`
- Create: `tests/steps/01-design-forensics.test.js`
- Create: `tests/fixtures/design-spec.json`

- [ ] **Step 1: Create fixture `tests/fixtures/design-spec.json`**

```json
{
  "colors": {
    "primary": "#2563eb", "secondary": "#f59e0b",
    "background": "#ffffff", "surface": "#f8fafc",
    "text": "#1e293b", "textMuted": "#64748b", "accent": "#dc2626"
  },
  "typography": {
    "headingFont": "Georgia, serif", "bodyFont": "Inter, sans-serif",
    "h1": { "size": "48px", "weight": "700", "lineHeight": "1.2" },
    "h2": { "size": "36px", "weight": "700", "lineHeight": "1.3" },
    "h3": { "size": "24px", "weight": "600", "lineHeight": "1.4" },
    "body": { "size": "18px", "weight": "400", "lineHeight": "1.6" },
    "small": { "size": "14px", "weight": "400" }
  },
  "layout": { "maxWidth": "800px", "contentPadding": "20px", "sectionPadding": "60px 20px" },
  "borderRadius": { "small": "4px", "medium": "8px", "large": "16px" },
  "shadows": { "card": "0 2px 8px rgba(0,0,0,0.08)", "button": "none" },
  "components": {
    "ctaButton": {
      "background": "#ff6b00", "color": "#ffffff", "borderRadius": "4px",
      "padding": "16px 32px", "fontSize": "20px", "fontWeight": "700", "textTransform": "uppercase"
    },
    "testimonialCard": { "background": "#f8fafc", "borderRadius": "8px", "padding": "24px", "border": "1px solid #e2e8f0" },
    "calloutBox": { "background": "#fff7ed", "border": "2px solid #f59e0b", "borderRadius": "8px", "padding": "24px" }
  },
  "sections": ["hero", "problem", "solution", "testimonials", "guarantee", "cta", "footer"],
  "layoutPattern": "single-column"
}
```

- [ ] **Step 2: Write the failing test**

```javascript
// tests/steps/01-design-forensics.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdirSync, rmSync } from 'node:fs';
import { join } from 'node:path';
import { readFileSync } from 'node:fs';
import { runDesignForensics } from '../../steps/01-design-forensics.js';

const FIXTURE = JSON.parse(readFileSync('tests/fixtures/design-spec.json', 'utf8'));
const TMP = '/tmp/advertorial-test-step1';

test('runDesignForensics returns design spec and writes design-spec.json', async () => {
  mkdirSync(TMP, { recursive: true });
  const origFetch = global.fetch;
  let fetchCallCount = 0;
  global.fetch = async (url, opts) => {
    fetchCallCount++;
    if (url.includes('anthropic')) {
      return {
        ok: true,
        json: async () => ({ content: [{ type: 'text', text: JSON.stringify(FIXTURE) }] })
      };
    }
    // scraper call
    return { ok: true, text: async () => '<html><body>test page</body></html>' };
  };

  const result = await runDesignForensics('https://example.com', TMP);
  assert.equal(result.colors.primary, '#2563eb');
  assert.ok(Array.isArray(result.sections));
  assert.equal(fetchCallCount, 2); // one scrape + one Claude call

  const written = JSON.parse(readFileSync(join(TMP, 'design-spec.json'), 'utf8'));
  assert.deepEqual(written, FIXTURE);

  global.fetch = origFetch;
  rmSync(TMP, { recursive: true });
});

test('runDesignForensics skips scrape+Claude if design-spec.json already exists', async () => {
  mkdirSync(TMP, { recursive: true });
  const { writeFileSync } = await import('node:fs');
  writeFileSync(join(TMP, 'design-spec.json'), JSON.stringify(FIXTURE));

  let fetchCalled = false;
  const orig = global.fetch;
  global.fetch = async () => { fetchCalled = true; return {}; };

  const result = await runDesignForensics('https://example.com', TMP);
  assert.equal(fetchCalled, false);
  assert.equal(result.colors.primary, '#2563eb');

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 3: Run test to verify it fails**

```bash
node --test tests/steps/01-design-forensics.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 4: Implement `steps/01-design-forensics.js`**

```javascript
// steps/01-design-forensics.js
import { readFileSync, writeFileSync, existsSync } from 'node:fs';
import { join } from 'node:path';
import { fetchPageHtml, truncateHtml } from '../lib/scraper.js';
import { callClaude, extractJson } from '../lib/claude.js';

const SYSTEM = `You are a CSS and design systems analyst. Analyze an HTML page and extract a complete design specification. Return ONLY valid JSON — no commentary, no markdown fences.`;

function buildPrompt(html) {
  return `Analyze this HTML page's visual design and extract all design tokens into the following JSON schema. Be precise about exact values found in CSS.

Return this exact schema (fill in all values from the HTML):
{
  "colors": { "primary":"#hex","secondary":"#hex","background":"#hex","surface":"#hex","text":"#hex","textMuted":"#hex","accent":"#hex" },
  "typography": {
    "headingFont":"font-stack","bodyFont":"font-stack",
    "h1":{"size":"Xpx","weight":"700","lineHeight":"1.2"},
    "h2":{"size":"Xpx","weight":"700","lineHeight":"1.3"},
    "h3":{"size":"Xpx","weight":"600","lineHeight":"1.4"},
    "body":{"size":"Xpx","weight":"400","lineHeight":"1.6"},
    "small":{"size":"Xpx","weight":"400"}
  },
  "layout":{"maxWidth":"Xpx","contentPadding":"Xpx","sectionPadding":"Xpx Xpx"},
  "borderRadius":{"small":"Xpx","medium":"Xpx","large":"Xpx"},
  "shadows":{"card":"...","button":"..."},
  "components":{
    "ctaButton":{"background":"#hex","color":"#hex","borderRadius":"Xpx","padding":"Xpx Xpx","fontSize":"Xpx","fontWeight":"700","textTransform":"uppercase|none"},
    "testimonialCard":{"background":"#hex","borderRadius":"Xpx","padding":"Xpx","border":"..."},
    "calloutBox":{"background":"#hex","border":"...","borderRadius":"Xpx","padding":"Xpx"}
  },
  "sections":["ordered","list","of","section","ids","found"],
  "layoutPattern":"single-column"
}

HTML source:
${html}`;
}

export async function runDesignForensics(referenceUrl, outputDir) {
  const specPath = join(outputDir, 'design-spec.json');
  if (existsSync(specPath)) {
    console.log('  [1] Design forensics: cached ✓');
    return JSON.parse(readFileSync(specPath, 'utf8'));
  }

  console.log('  [1] Design forensics: fetching reference URL...');
  const rawHtml = await fetchPageHtml(referenceUrl);
  const html = truncateHtml(rawHtml);

  console.log('  [1] Design forensics: analyzing with Claude...');
  const rawResponse = await callClaude(SYSTEM, buildPrompt(html));
  const spec = extractJson(rawResponse);

  writeFileSync(specPath, JSON.stringify(spec, null, 2));
  console.log('  [1] Design forensics: done ✓');
  return spec;
}
```

- [ ] **Step 5: Run test to verify it passes**

```bash
node --test tests/steps/01-design-forensics.test.js
```

Expected: 2 tests pass

- [ ] **Step 6: Commit**

```bash
git add steps/01-design-forensics.js tests/steps/01-design-forensics.test.js tests/fixtures/design-spec.json
git commit -m "feat: step 1 design forensics — scrape + Claude design system extraction"
```

---

## Task 6: Step 2 — Copy Mapping

**Files:**
- Create: `steps/02-copy-mapping.js`
- Create: `tests/steps/02-copy-mapping.test.js`
- Create: `tests/fixtures/copy-map.json`
- Create: `tests/fixtures/sample-brief.md`

- [ ] **Step 1: Create fixtures**

`tests/fixtures/sample-brief.md`:
```markdown
# Stop Living With Joint Pain

## The Hidden Cause Doctors Won't Tell You

Every year, 54 million Americans suffer needlessly from joint pain...

## Testimonials

**Mary K., 67, Florida**
"I can finally walk my dog again!" — 5 stars

## Get Relief Today

[Order Now — 50% Off] Limited time offer. 60-day guarantee.

*These statements have not been evaluated by the FDA.*
```

`tests/fixtures/copy-map.json`:
```json
{
  "sections": [
    {
      "id": "hero",
      "designSection": "hero",
      "headline": "Stop Living With Joint Pain",
      "subheadline": "The Hidden Cause Doctors Won't Tell You",
      "body": ["Every year, 54 million Americans suffer needlessly from joint pain..."],
      "bullets": [],
      "cta": null,
      "testimonials": [],
      "stats": [],
      "imageSlots": [
        {
          "id": "hero-image",
          "type": "lifestyle",
          "aspectRatio": "16:9",
          "context": "Senior person walking outdoors pain-free, golden hour lighting",
          "placement": "hero section feature image"
        }
      ]
    },
    {
      "id": "testimonials",
      "designSection": "testimonials",
      "headline": "Real People, Real Results",
      "subheadline": "",
      "body": [],
      "bullets": [],
      "cta": null,
      "testimonials": [{ "quote": "I can finally walk my dog again!", "author": "Mary K., 67, Florida", "rating": 5 }],
      "stats": [],
      "imageSlots": [
        {
          "id": "testimonial-mary-photo",
          "type": "portrait",
          "aspectRatio": "1:1",
          "context": "Friendly senior woman smiling, outdoor natural light, casual clothes",
          "placement": "next to testimonial quote"
        }
      ]
    },
    {
      "id": "cta",
      "designSection": "cta",
      "headline": "Get Relief Today",
      "subheadline": "",
      "body": [],
      "bullets": [],
      "cta": { "text": "Order Now — 50% Off", "subtext": "Limited time offer. 60-day guarantee." },
      "testimonials": [],
      "stats": [],
      "imageSlots": []
    },
    {
      "id": "footer",
      "designSection": "footer",
      "headline": "",
      "subheadline": "",
      "body": ["These statements have not been evaluated by the FDA."],
      "bullets": [],
      "cta": null,
      "testimonials": [],
      "stats": [],
      "imageSlots": []
    }
  ]
}
```

- [ ] **Step 2: Write the failing test**

```javascript
// tests/steps/02-copy-mapping.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdirSync, rmSync, readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { runCopyMapping } from '../../steps/02-copy-mapping.js';

const DESIGN_SPEC = JSON.parse(readFileSync('tests/fixtures/design-spec.json', 'utf8'));
const COPY_MAP = JSON.parse(readFileSync('tests/fixtures/copy-map.json', 'utf8'));
const BRIEF = readFileSync('tests/fixtures/sample-brief.md', 'utf8');
const TMP = '/tmp/advertorial-test-step2';

test('runCopyMapping returns section map with image slots', async () => {
  mkdirSync(TMP, { recursive: true });
  const orig = global.fetch;
  global.fetch = async () => ({
    ok: true,
    json: async () => ({ content: [{ type: 'text', text: JSON.stringify(COPY_MAP) }] })
  });

  const result = await runCopyMapping(BRIEF, DESIGN_SPEC, TMP);
  assert.ok(Array.isArray(result.sections));
  assert.ok(result.sections.length > 0);
  const heroSection = result.sections.find(s => s.id === 'hero');
  assert.ok(heroSection, 'should have hero section');
  assert.ok(Array.isArray(heroSection.imageSlots));

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});

test('runCopyMapping skips Claude if copy-map.json already exists', async () => {
  mkdirSync(TMP, { recursive: true });
  writeFileSync(join(TMP, 'copy-map.json'), JSON.stringify(COPY_MAP));

  let called = false;
  const orig = global.fetch;
  global.fetch = async () => { called = true; return {}; };

  await runCopyMapping(BRIEF, DESIGN_SPEC, TMP);
  assert.equal(called, false);

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 3: Run test to verify it fails**

```bash
node --test tests/steps/02-copy-mapping.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 4: Implement `steps/02-copy-mapping.js`**

```javascript
// steps/02-copy-mapping.js
import { readFileSync, writeFileSync, existsSync } from 'node:fs';
import { join } from 'node:path';
import { callClaude, extractJson } from '../lib/claude.js';

const SYSTEM = `You are a content strategist mapping marketing copy to webpage sections. Return ONLY valid JSON — no commentary, no markdown fences.`;

function buildPrompt(markdownContent, designSpec) {
  return `Map this markdown advertorial brief to the page sections defined in the design spec.

Design sections available: ${JSON.stringify(designSpec.sections)}
Design layout: ${designSpec.layoutPattern}

For each section of copy, identify:
1. Which design section it maps to
2. The exact content (headline, subheadline, body paragraphs, bullets, CTA, testimonials, stats)
3. What images are needed and where

Image slot types: hero (16:9), lifestyle (16:9 or 4:3), portrait (1:1 or 3:4), infographic (4:3), icon (1:1), badge (1:1)
Image slot IDs must be lowercase kebab-case, unique, and descriptive (e.g., "hero-main", "testimonial-mary-photo").

Return this exact schema:
{
  "sections": [
    {
      "id": "section-id",
      "designSection": "matching design section name",
      "headline": "...",
      "subheadline": "...",
      "body": ["paragraph 1", "paragraph 2"],
      "bullets": ["item 1", "item 2"],
      "cta": { "text": "...", "subtext": "..." } or null,
      "testimonials": [{ "quote": "...", "author": "...", "rating": 5 }],
      "stats": [{ "value": "...", "label": "..." }],
      "imageSlots": [
        {
          "id": "unique-kebab-id",
          "type": "hero|lifestyle|portrait|infographic|icon|badge",
          "aspectRatio": "16:9|4:3|3:4|1:1",
          "context": "what this image should depict",
          "placement": "where on the page"
        }
      ]
    }
  ]
}

Markdown brief:
${markdownContent}`;
}

export async function runCopyMapping(markdownContent, designSpec, outputDir) {
  const mapPath = join(outputDir, 'copy-map.json');
  if (existsSync(mapPath)) {
    console.log('  [2] Copy mapping: cached ✓');
    return JSON.parse(readFileSync(mapPath, 'utf8'));
  }

  console.log('  [2] Copy mapping: analyzing with Claude...');
  const rawResponse = await callClaude(SYSTEM, buildPrompt(markdownContent, designSpec));
  const copyMap = extractJson(rawResponse);

  writeFileSync(mapPath, JSON.stringify(copyMap, null, 2));
  console.log('  [2] Copy mapping: done ✓');
  return copyMap;
}
```

- [ ] **Step 5: Run test to verify it passes**

```bash
node --test tests/steps/02-copy-mapping.test.js
```

Expected: 2 tests pass

- [ ] **Step 6: Commit**

```bash
git add steps/02-copy-mapping.js tests/steps/02-copy-mapping.test.js tests/fixtures/copy-map.json tests/fixtures/sample-brief.md
git commit -m "feat: step 2 copy mapping — markdown brief mapped to design sections"
```

---

## Task 7: Step 3 — HTML Generation

**Files:**
- Create: `steps/03-html-generation.js`
- Create: `tests/steps/03-html-generation.test.js`

- [ ] **Step 1: Write the failing test**

```javascript
// tests/steps/03-html-generation.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdirSync, rmSync, readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { runHtmlGeneration } from '../../steps/03-html-generation.js';

const DESIGN_SPEC = JSON.parse(readFileSync('tests/fixtures/design-spec.json', 'utf8'));
const COPY_MAP = JSON.parse(readFileSync('tests/fixtures/copy-map.json', 'utf8'));
const TMP = '/tmp/advertorial-test-step3';

const MOCK_HTML = `<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Test Advertorial</title></head>
<body>
  <section id="hero">
    <img src="GENERATE:hero-image" alt="Hero" />
    <h1>Stop Living With Joint Pain</h1>
  </section>
  <!-- GENERATE_SVG:trust-badge -->
</body>
</html>`;

test('runHtmlGeneration returns HTML string and writes advertorial.html', async () => {
  mkdirSync(TMP, { recursive: true });
  const orig = global.fetch;
  global.fetch = async () => ({
    ok: true,
    json: async () => ({ content: [{ type: 'text', text: MOCK_HTML }] })
  });

  const result = await runHtmlGeneration(DESIGN_SPEC, COPY_MAP, TMP);
  assert.match(result, /<!DOCTYPE html>/i);
  assert.match(result, /GENERATE:hero-image/);

  const written = readFileSync(join(TMP, 'advertorial.html'), 'utf8');
  assert.equal(written, MOCK_HTML);

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});

test('runHtmlGeneration strips markdown fences if Claude wraps output', async () => {
  mkdirSync(TMP, { recursive: true });
  const orig = global.fetch;
  global.fetch = async () => ({
    ok: true,
    json: async () => ({
      content: [{ type: 'text', text: '```html\n' + MOCK_HTML + '\n```' }]
    })
  });

  const result = await runHtmlGeneration(DESIGN_SPEC, COPY_MAP, TMP);
  assert.doesNotMatch(result, /```/);
  assert.match(result, /<!DOCTYPE html>/i);

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});

test('runHtmlGeneration skips Claude if advertorial.html already exists', async () => {
  mkdirSync(TMP, { recursive: true });
  writeFileSync(join(TMP, 'advertorial.html'), MOCK_HTML);

  let called = false;
  const orig = global.fetch;
  global.fetch = async () => { called = true; return {}; };

  const result = await runHtmlGeneration(DESIGN_SPEC, COPY_MAP, TMP);
  assert.equal(called, false);
  assert.match(result, /<!DOCTYPE html>/i);

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
node --test tests/steps/03-html-generation.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 3: Implement `steps/03-html-generation.js`**

```javascript
// steps/03-html-generation.js
import { readFileSync, writeFileSync, existsSync } from 'node:fs';
import { join } from 'node:path';
import { callClaude } from '../lib/claude.js';

const SYSTEM = `You are a senior frontend engineer specializing in direct-response landing pages. Generate complete, production-quality single-file HTML. Return ONLY the raw HTML starting with <!DOCTYPE html> — no markdown, no explanation, no code fences.`;

function stripHtmlFences(text) {
  return text.replace(/^```(?:html)?\s*/i, '').replace(/\s*```\s*$/, '').trim();
}

function buildPrompt(designSpec, copyMap) {
  return `Generate a complete advertorial HTML page with these requirements:

1. Single file, starts with <!DOCTYPE html>
2. Uses Tailwind CDN: <script src="https://cdn.tailwindcss.com"></script>
3. Defines CSS custom properties in :root for ALL design tokens from the spec
4. Uses the exact colors, fonts, spacing, border-radius values from the design spec
5. Contains every section and piece of copy from the content map — NO placeholder text
6. For photo/lifestyle/portrait/infographic image slots: <img src="GENERATE:[slot-id]" alt="[context]" class="w-full" />
7. For icon/badge image slots: <!-- GENERATE_SVG:[slot-id] -->
8. Fully responsive (mobile-first Tailwind classes)
9. Smooth fade-in on scroll using IntersectionObserver (inline <script> at bottom)
10. Hover/active states on all CTA buttons

Design specification:
${JSON.stringify(designSpec, null, 2)}

Content map (use ALL sections and copy exactly as written):
${JSON.stringify(copyMap, null, 2)}

Image slot IDs MUST exactly match these slot IDs from the content map:
${copyMap.sections.flatMap(s => s.imageSlots.map(img => `- ${img.id} (${img.type}, ${img.aspectRatio})`)).join('\n')}`;
}

export async function runHtmlGeneration(designSpec, copyMap, outputDir) {
  const htmlPath = join(outputDir, 'advertorial.html');
  if (existsSync(htmlPath)) {
    console.log('  [3] HTML generation: cached ✓');
    return readFileSync(htmlPath, 'utf8');
  }

  console.log('  [3] HTML generation: generating with Claude (this may take 60s)...');
  const rawResponse = await callClaude(SYSTEM, buildPrompt(designSpec, copyMap), 16000);
  const html = stripHtmlFences(rawResponse);

  writeFileSync(htmlPath, html);
  console.log('  [3] HTML generation: done ✓');
  return html;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
node --test tests/steps/03-html-generation.test.js
```

Expected: 3 tests pass

- [ ] **Step 5: Commit**

```bash
git add steps/03-html-generation.js tests/steps/03-html-generation.test.js
git commit -m "feat: step 3 HTML generation — full advertorial page with GENERATE: placeholders"
```

---

## Task 8: Step 4 — Image Prompts + SVG Generation

**Files:**
- Create: `steps/04-image-prompts.js`
- Create: `tests/steps/04-image-prompts.test.js`
- Create: `tests/fixtures/image-prompts.json`

- [ ] **Step 1: Create fixture `tests/fixtures/image-prompts.json`**

```json
{
  "slots": [
    {
      "id": "hero-image",
      "type": "photo",
      "aspectRatio": "16:9",
      "prompt": "Professional lifestyle photography, happy senior couple in their 60s walking hand-in-hand on a sunny beach at golden hour, warm amber tones, soft bokeh background, ultra realistic, commercial photography",
      "negativePrompt": "blurry, text, watermark, cartoon, illustration, low quality",
      "outputFile": "advertorial_images/hero-image.jpg"
    },
    {
      "id": "testimonial-mary-photo",
      "type": "photo",
      "aspectRatio": "1:1",
      "prompt": "Portrait photo of a friendly senior woman in her late 60s, warm smile, casual blue cardigan, outdoor natural light, shallow depth of field, professional headshot style",
      "negativePrompt": "blurry, text, watermark, cartoon, stock photo, fake looking",
      "outputFile": "advertorial_images/testimonial-mary-photo.jpg"
    },
    {
      "id": "trust-badge",
      "type": "svg",
      "svgContent": "<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 120' width='120' height='120'><circle cx='60' cy='60' r='55' fill='#1a56db'/><text x='60' y='45' text-anchor='middle' fill='white' font-size='13' font-weight='bold' font-family='Arial'>FDA</text><text x='60' y='65' text-anchor='middle' fill='white' font-size='9' font-family='Arial'>REGISTERED</text><text x='60' y='82' text-anchor='middle' fill='white' font-size='9' font-family='Arial'>FACILITY</text></svg>",
      "outputFile": null
    }
  ]
}
```

- [ ] **Step 2: Write the failing test**

```javascript
// tests/steps/04-image-prompts.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdirSync, rmSync, readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { runImagePrompts } from '../../steps/04-image-prompts.js';

const DESIGN_SPEC = JSON.parse(readFileSync('tests/fixtures/design-spec.json', 'utf8'));
const COPY_MAP = JSON.parse(readFileSync('tests/fixtures/copy-map.json', 'utf8'));
const PROMPTS = JSON.parse(readFileSync('tests/fixtures/image-prompts.json', 'utf8'));
const TMP = '/tmp/advertorial-test-step4';

test('runImagePrompts returns slots with prompts and SVG content', async () => {
  mkdirSync(TMP, { recursive: true });
  const orig = global.fetch;
  global.fetch = async () => ({
    ok: true,
    json: async () => ({ content: [{ type: 'text', text: JSON.stringify(PROMPTS) }] })
  });

  const result = await runImagePrompts(DESIGN_SPEC, COPY_MAP, TMP);
  assert.ok(Array.isArray(result.slots));
  const photoSlot = result.slots.find(s => s.type === 'photo');
  assert.ok(photoSlot.prompt.length > 20, 'prompt should be descriptive');
  assert.ok(photoSlot.outputFile, 'photo slot should have outputFile');
  const svgSlot = result.slots.find(s => s.type === 'svg');
  assert.ok(svgSlot.svgContent.includes('<svg'), 'SVG slot should have inline SVG');
  assert.equal(svgSlot.outputFile, null);

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});

test('runImagePrompts skips Claude if image-prompts.json already exists', async () => {
  mkdirSync(TMP, { recursive: true });
  writeFileSync(join(TMP, 'image-prompts.json'), JSON.stringify(PROMPTS));

  let called = false;
  const orig = global.fetch;
  global.fetch = async () => { called = true; return {}; };

  await runImagePrompts(DESIGN_SPEC, COPY_MAP, TMP);
  assert.equal(called, false);

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 3: Run test to verify it fails**

```bash
node --test tests/steps/04-image-prompts.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 4: Implement `steps/04-image-prompts.js`**

```javascript
// steps/04-image-prompts.js
import { readFileSync, writeFileSync, existsSync } from 'node:fs';
import { join } from 'node:path';
import { callClaude, extractJson } from '../lib/claude.js';

const SYSTEM = `You are an expert at writing commercial image generation prompts and SVG icon design. Return ONLY valid JSON — no commentary, no markdown fences.`;

function buildPrompt(designSpec, copyMap) {
  const allSlots = copyMap.sections.flatMap(s => s.imageSlots);
  const colorPalette = Object.values(designSpec.colors).join(', ');

  return `Generate precise image prompts and inline SVGs for each image slot below.

Brand color palette: ${colorPalette}
Brand aesthetic: clean, trustworthy, health/wellness, warm and inviting

For each slot, return one of:
- Photo/lifestyle/portrait/infographic: { "id":"...", "type":"photo", "aspectRatio":"...", "prompt":"ultra-detailed commercial photography prompt", "negativePrompt":"blurry, text, watermark, cartoon", "outputFile":"advertorial_images/[id].jpg" }
- Icon/badge: { "id":"...", "type":"svg", "svgContent":"<svg ...complete inline SVG markup...>", "outputFile":null }

Rules:
- Photo prompts must be 20+ words, describing lighting, style, subject, mood
- SVG must be self-contained with xmlns, viewBox, width, height attributes
- Use brand colors in SVG elements where appropriate
- Wrap all slots in: { "slots": [...] }

Image slots to process:
${JSON.stringify(allSlots, null, 2)}`;
}

export async function runImagePrompts(designSpec, copyMap, outputDir) {
  const promptsPath = join(outputDir, 'image-prompts.json');
  if (existsSync(promptsPath)) {
    console.log('  [4] Image prompts: cached ✓');
    return JSON.parse(readFileSync(promptsPath, 'utf8'));
  }

  console.log('  [4] Image prompts: generating with Claude...');
  const rawResponse = await callClaude(SYSTEM, buildPrompt(designSpec, copyMap));
  const prompts = extractJson(rawResponse);

  writeFileSync(promptsPath, JSON.stringify(prompts, null, 2));
  console.log('  [4] Image prompts: done ✓');
  return prompts;
}
```

- [ ] **Step 5: Run test to verify it passes**

```bash
node --test tests/steps/04-image-prompts.test.js
```

Expected: 2 tests pass

- [ ] **Step 6: Commit**

```bash
git add steps/04-image-prompts.js tests/steps/04-image-prompts.test.js tests/fixtures/image-prompts.json
git commit -m "feat: step 4 image prompts — detailed photo prompts and inline SVG generation"
```

---

## Task 9: Google Imagen Wrapper

**Files:**
- Create: `lib/imagen.js`
- Create: `tests/lib/imagen.test.js`

- [ ] **Step 1: Write the failing test**

```javascript
// tests/lib/imagen.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdirSync, rmSync, existsSync } from 'node:fs';
import { generateImage } from '../../lib/imagen.js';

const TMP = '/tmp/advertorial-test-imagen';

// A minimal 1x1 JPEG in base64
const FAKE_JPEG_B64 = '/9j/4AAQSkZJRgABAQEASABIAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/wAARC';

test('generateImage saves JPEG from Imagen 4 primary response', async () => {
  mkdirSync(TMP, { recursive: true });
  process.env.GEMINI_API_KEY = 'test-gemini-key';
  const orig = global.fetch;
  global.fetch = async (url) => {
    assert.match(url, /imagen-4\.0-generate-001/);
    return {
      ok: true,
      json: async () => ({
        predictions: [{ bytesBase64Encoded: FAKE_JPEG_B64, mimeType: 'image/jpeg' }]
      })
    };
  };

  const outPath = `${TMP}/test-image.jpg`;
  const success = await generateImage('A test prompt', '16:9', outPath);
  assert.equal(success, true);
  assert.ok(existsSync(outPath));

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});

test('generateImage falls back to nano-banana-pro on Imagen 4 failure', async () => {
  mkdirSync(TMP, { recursive: true });
  process.env.GEMINI_API_KEY = 'test-key';
  const orig = global.fetch;
  let callCount = 0;
  global.fetch = async (url) => {
    callCount++;
    if (url.includes('imagen-4')) {
      return { ok: false, status: 429, json: async () => ({ error: { message: 'quota' } }) };
    }
    // fallback
    assert.match(url, /nano-banana-pro/);
    return {
      ok: true,
      json: async () => ({
        candidates: [{
          content: {
            parts: [
              { text: 'Here is the image:' },
              { inlineData: { mimeType: 'image/jpeg', data: FAKE_JPEG_B64 } }
            ]
          }
        }]
      })
    };
  };

  const outPath = `${TMP}/fallback-image.jpg`;
  const success = await generateImage('A test prompt', '1:1', outPath);
  assert.equal(success, true);
  assert.equal(callCount, 2);

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});

test('generateImage returns false if both endpoints fail', async () => {
  const orig = global.fetch;
  global.fetch = async () => ({ ok: false, status: 500, json: async () => ({}) });

  const success = await generateImage('test', '16:9', '/tmp/nope.jpg');
  assert.equal(success, false);

  global.fetch = orig;
});

test('generateImage skips fetch if output file already exists', async () => {
  mkdirSync(TMP, { recursive: true });
  const { writeFileSync } = await import('node:fs');
  const outPath = `${TMP}/existing.jpg`;
  writeFileSync(outPath, Buffer.from('fake jpeg'));

  let called = false;
  const orig = global.fetch;
  global.fetch = async () => { called = true; return {}; };

  const success = await generateImage('test', '16:9', outPath);
  assert.equal(success, true);
  assert.equal(called, false);

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
node --test tests/lib/imagen.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 3: Implement `lib/imagen.js`**

```javascript
// lib/imagen.js
import { writeFileSync, existsSync } from 'node:fs';

const BASE = 'https://generativelanguage.googleapis.com/v1beta/models';

function delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function imagen4(prompt, aspectRatio) {
  const url = `${BASE}/imagen-4.0-generate-001:predict?key=${process.env.GEMINI_API_KEY}`;
  const response = await fetch(url, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({
      instances: [{ prompt }],
      parameters: { aspectRatio, sampleCount: 1 }
    })
  });
  if (!response.ok) {
    const err = await response.json();
    throw new Error(`Imagen4 ${response.status}: ${err.error?.message}`);
  }
  const data = await response.json();
  return data.predictions[0].bytesBase64Encoded;
}

async function nanoBananaPro(prompt) {
  const url = `${BASE}/nano-banana-pro-preview:generateContent?key=${process.env.GEMINI_API_KEY}`;
  const response = await fetch(url, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({
      contents: [{ parts: [{ text: prompt }] }],
      generationConfig: { responseModalities: ['IMAGE'] }
    })
  });
  if (!response.ok) {
    const err = await response.json();
    throw new Error(`NanoBanana ${response.status}: ${err.error?.message}`);
  }
  const data = await response.json();
  const parts = data.candidates?.[0]?.content?.parts ?? [];
  const imagePart = parts.find(p => p.inlineData?.data);
  if (!imagePart) throw new Error('NanoBanana: no image in response');
  return imagePart.inlineData.data;
}

export async function generateImage(prompt, aspectRatio, outputPath) {
  if (existsSync(outputPath)) return true;

  let b64 = null;

  try {
    b64 = await imagen4(prompt, aspectRatio);
  } catch (err) {
    console.log(`    Imagen4 failed (${err.message}), trying fallback...`);
    await delay(2000);
    try {
      b64 = await nanoBananaPro(prompt);
    } catch (err2) {
      console.log(`    Fallback also failed: ${err2.message}`);
      return false;
    }
  }

  writeFileSync(outputPath, Buffer.from(b64, 'base64'));
  await delay(2000);
  return true;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
node --test tests/lib/imagen.test.js
```

Expected: 4 tests pass

- [ ] **Step 5: Commit**

```bash
git add lib/imagen.js tests/lib/imagen.test.js
git commit -m "feat: Google Imagen wrapper with Imagen 4 primary and nano-banana-pro fallback"
```

---

## Task 10: Step 5 — Image Generation

**Files:**
- Create: `steps/05-image-generation.js`
- Create: `tests/steps/05-image-generation.test.js`

- [ ] **Step 1: Write the failing test**

```javascript
// tests/steps/05-image-generation.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdirSync, rmSync, existsSync } from 'node:fs';
import { join } from 'node:path';
import { runImageGeneration } from '../../steps/05-image-generation.js';

const PROMPTS = {
  slots: [
    { id: 'hero-image', type: 'photo', aspectRatio: '16:9', prompt: 'A happy couple', negativePrompt: 'blurry', outputFile: 'advertorial_images/hero-image.jpg' },
    { id: 'trust-badge', type: 'svg', svgContent: '<svg></svg>', outputFile: null }
  ]
};
const TMP = '/tmp/advertorial-test-step5';
const FAKE_B64 = 'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==';

test('runImageGeneration generates JPEGs for photo slots and skips SVG slots', async () => {
  mkdirSync(`${TMP}/advertorial_images`, { recursive: true });
  process.env.GEMINI_API_KEY = 'test-key';
  const orig = global.fetch;
  global.fetch = async () => ({
    ok: true,
    json: async () => ({ predictions: [{ bytesBase64Encoded: FAKE_B64 }] })
  });

  const results = await runImageGeneration(PROMPTS, TMP);
  assert.ok(results['hero-image'], 'photo slot should succeed');
  assert.equal(results['trust-badge'], undefined, 'SVG slot should not be in results');
  assert.ok(existsSync(join(TMP, 'advertorial_images/hero-image.jpg')));

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});

test('runImageGeneration skips slots where output file already exists', async () => {
  mkdirSync(`${TMP}/advertorial_images`, { recursive: true });
  const { writeFileSync } = await import('node:fs');
  writeFileSync(join(TMP, 'advertorial_images/hero-image.jpg'), Buffer.from('existing'));

  let fetchCalled = false;
  const orig = global.fetch;
  global.fetch = async () => { fetchCalled = true; return {}; };

  await runImageGeneration(PROMPTS, TMP);
  assert.equal(fetchCalled, false);

  global.fetch = orig;
  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
node --test tests/steps/05-image-generation.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 3: Implement `steps/05-image-generation.js`**

```javascript
// steps/05-image-generation.js
import { join } from 'node:path';
import { generateImage } from '../lib/imagen.js';

export async function runImageGeneration(imagePrompts, outputDir) {
  const photoSlots = imagePrompts.slots.filter(s => s.type === 'photo');
  const results = {};

  console.log(`  [5] Image generation: ${photoSlots.length} photo slots to generate...`);

  for (const slot of photoSlots) {
    const outputPath = join(outputDir, slot.outputFile);
    console.log(`    Generating ${slot.id} (${slot.aspectRatio})...`);
    const success = await generateImage(slot.prompt, slot.aspectRatio, outputPath);
    results[slot.id] = success;
    if (!success) console.log(`    ⚠ ${slot.id} failed — placeholder will remain in HTML`);
  }

  const succeeded = Object.values(results).filter(Boolean).length;
  console.log(`  [5] Image generation: ${succeeded}/${photoSlots.length} succeeded ✓`);
  return results;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
node --test tests/steps/05-image-generation.test.js
```

Expected: 2 tests pass

- [ ] **Step 5: Commit**

```bash
git add steps/05-image-generation.js tests/steps/05-image-generation.test.js
git commit -m "feat: step 5 image generation — iterate photo slots with skip-if-exists support"
```

---

## Task 11: Step 6 — Assembly

**Files:**
- Create: `steps/06-assembly.js`
- Create: `tests/steps/06-assembly.test.js`

- [ ] **Step 1: Write the failing test**

```javascript
// tests/steps/06-assembly.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdirSync, rmSync, readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { runAssembly } from '../../steps/06-assembly.js';

const TMP = '/tmp/advertorial-test-step6';

const RAW_HTML = `<!DOCTYPE html>
<html>
<body>
  <img src="GENERATE:hero-image" alt="Hero" />
  <img src="GENERATE:testimonial-photo" alt="Mary" />
  <!-- GENERATE_SVG:trust-badge -->
  <p>Content here</p>
</body>
</html>`;

const PROMPTS = {
  slots: [
    { id: 'hero-image', type: 'photo', outputFile: 'advertorial_images/hero-image.jpg' },
    { id: 'testimonial-photo', type: 'photo', outputFile: 'advertorial_images/testimonial-photo.jpg' },
    { id: 'trust-badge', type: 'svg', svgContent: '<svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="45"/></svg>', outputFile: null }
  ]
};

test('runAssembly replaces GENERATE: src attributes with relative paths', async () => {
  mkdirSync(TMP, { recursive: true });
  writeFileSync(join(TMP, 'advertorial.html'), RAW_HTML);

  const result = await runAssembly(RAW_HTML, PROMPTS, TMP);
  assert.match(result, /src="advertorial_images\/hero-image\.jpg"/);
  assert.match(result, /src="advertorial_images\/testimonial-photo\.jpg"/);
  assert.doesNotMatch(result, /GENERATE:hero-image/);

  rmSync(TMP, { recursive: true });
});

test('runAssembly replaces GENERATE_SVG comments with inline SVG', async () => {
  mkdirSync(TMP, { recursive: true });
  writeFileSync(join(TMP, 'advertorial.html'), RAW_HTML);

  const result = await runAssembly(RAW_HTML, PROMPTS, TMP);
  assert.match(result, /<svg viewBox="0 0 100 100">/);
  assert.doesNotMatch(result, /GENERATE_SVG:trust-badge/);

  rmSync(TMP, { recursive: true });
});

test('runAssembly writes assembled HTML to disk', async () => {
  mkdirSync(TMP, { recursive: true });
  writeFileSync(join(TMP, 'advertorial.html'), RAW_HTML);

  await runAssembly(RAW_HTML, PROMPTS, TMP);
  const written = readFileSync(join(TMP, 'advertorial.html'), 'utf8');
  assert.match(written, /src="advertorial_images\/hero-image\.jpg"/);

  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
node --test tests/steps/06-assembly.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 3: Implement `steps/06-assembly.js`**

```javascript
// steps/06-assembly.js
import { writeFileSync } from 'node:fs';
import { join } from 'node:path';

export async function runAssembly(html, imagePrompts, outputDir) {
  console.log('  [6] Assembly: replacing image placeholders...');
  let assembled = html;

  for (const slot of imagePrompts.slots) {
    if (slot.type === 'svg') {
      const svgPattern = new RegExp(`<!--\\s*GENERATE_SVG:${slot.id}\\s*-->`, 'g');
      assembled = assembled.replace(svgPattern, slot.svgContent);
    } else {
      const imgPattern = new RegExp(`src="GENERATE:${slot.id}"`, 'g');
      assembled = assembled.replace(imgPattern, `src="${slot.outputFile}"`);
    }
  }

  const htmlPath = join(outputDir, 'advertorial.html');
  writeFileSync(htmlPath, assembled);
  console.log('  [6] Assembly: done ✓');
  return assembled;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
node --test tests/steps/06-assembly.test.js
```

Expected: 3 tests pass

- [ ] **Step 5: Commit**

```bash
git add steps/06-assembly.js tests/steps/06-assembly.test.js
git commit -m "feat: step 6 assembly — replace GENERATE: placeholders with image paths and inline SVGs"
```

---

## Task 12: Step 7 — Deployment

**Files:**
- Create: `steps/07-deployment.js`
- Create: `tests/steps/07-deployment.test.js`

- [ ] **Step 1: Write the failing test**

```javascript
// tests/steps/07-deployment.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdirSync, rmSync, readFileSync, renameSync, existsSync } from 'node:fs';
import { join } from 'node:path';
import { runDeployment, parseVercelUrl } from '../../steps/07-deployment.js';

const TMP = '/tmp/advertorial-test-step7';

test('parseVercelUrl extracts URL from vercel CLI output', () => {
  const output = `
Vercel CLI 32.0.0
🔍  Inspect: https://vercel.com/team/project/abc123
✅  Production: https://advertorial-a1b2c3d4.vercel.app [3s]
  `;
  const url = parseVercelUrl(output);
  assert.equal(url, 'https://advertorial-a1b2c3d4.vercel.app');
});

test('parseVercelUrl extracts preview URL if no production line', () => {
  const output = 'https://my-project-xyz.vercel.app\nSome other output';
  const url = parseVercelUrl(output);
  assert.equal(url, 'https://my-project-xyz.vercel.app');
});

test('runDeployment creates vercel.json and renames advertorial.html to index.html', async () => {
  mkdirSync(TMP, { recursive: true });
  const { writeFileSync } = await import('node:fs');
  writeFileSync(join(TMP, 'advertorial.html'), '<html><body>Test</body></html>');

  const mockExec = (cmd) => {
    if (cmd.includes('vercel --yes')) {
      return 'https://advertorial-test.vercel.app\n';
    }
    return '';
  };

  const url = await runDeployment(TMP, 'test-run-id', mockExec);
  assert.equal(url, 'https://advertorial-test.vercel.app');

  const vercelJson = JSON.parse(readFileSync(join(TMP, 'vercel.json'), 'utf8'));
  assert.equal(vercelJson.name, 'advertorial-test-run-id');

  assert.ok(existsSync(join(TMP, 'index.html')));
  assert.ok(!existsSync(join(TMP, 'advertorial.html')));

  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 2: Run test to verify it fails**

```bash
node --test tests/steps/07-deployment.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 3: Implement `steps/07-deployment.js`**

```javascript
// steps/07-deployment.js
import { writeFileSync, renameSync } from 'node:fs';
import { join } from 'node:path';
import { execSync } from 'node:child_process';

export function parseVercelUrl(output) {
  const productionMatch = output.match(/Production:\s+(https:\/\/[^\s\[]+)/);
  if (productionMatch) return productionMatch[1].trim();
  const anyUrlMatch = output.match(/(https:\/\/[a-zA-Z0-9-]+\.vercel\.app)/);
  if (anyUrlMatch) return anyUrlMatch[1];
  throw new Error('Could not parse Vercel URL from output:\n' + output);
}

export async function runDeployment(outputDir, runId, exec = execSync) {
  console.log('  [7] Deployment: preparing Vercel project...');

  // Write vercel.json with project name to avoid interactive prompt
  writeFileSync(
    join(outputDir, 'vercel.json'),
    JSON.stringify({ name: `advertorial-${runId}` }, null, 2)
  );

  // Vercel serves index.html as root — rename advertorial.html
  renameSync(join(outputDir, 'advertorial.html'), join(outputDir, 'index.html'));

  console.log('  [7] Deployment: deploying to Vercel (vercel --yes)...');
  const output = exec(`cd "${outputDir}" && vercel --yes --prod 2>&1`, { encoding: 'utf8' });

  const url = parseVercelUrl(output);
  console.log(`  [7] Deployment: live at ${url} ✓`);
  return url;
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
node --test tests/steps/07-deployment.test.js
```

Expected: 3 tests pass

- [ ] **Step 5: Commit**

```bash
git add steps/07-deployment.js tests/steps/07-deployment.test.js
git commit -m "feat: step 7 deployment — vercel.json config, index.html rename, URL parsing"
```

---

## Task 13: Orchestrator Wiring

**Files:**
- Modify: `run.js` (replace skeleton body with full pipeline)

- [ ] **Step 1: Run all tests to establish baseline before modifying**

```bash
node --test tests/lib/*.test.js tests/steps/*.test.js
```

Expected: all tests pass

- [ ] **Step 2: Replace `main()` body in `run.js` with full pipeline**

Replace the `// Steps wired in Task 13` comment and everything after it inside `main()` with:

```javascript
  const { createState } = await import('./lib/state.js');
  const { runDesignForensics } = await import('./steps/01-design-forensics.js');
  const { runCopyMapping } = await import('./steps/02-copy-mapping.js');
  const { runHtmlGeneration } = await import('./steps/03-html-generation.js');
  const { runImagePrompts } = await import('./steps/04-image-prompts.js');
  const { runImageGeneration } = await import('./steps/05-image-generation.js');
  const { runAssembly } = await import('./steps/06-assembly.js');
  const { runDeployment } = await import('./steps/07-deployment.js');

  const state = createState(outputDir);

  if (args.force) {
    console.log('  --force: clearing all cached state\n');
    ['step1','step2','step3','step4','step5','step6','step7'].forEach(s => state.clearStep(s));
  }

  // Step 1
  const designSpec = state.isStepDone('step1')
    ? state.getStepData('step1')
    : await runDesignForensics(args.reference, outputDir);
  if (!state.isStepDone('step1')) state.markStepDone('step1', designSpec);

  // Step 2
  const copyMap = state.isStepDone('step2')
    ? state.getStepData('step2')
    : await runCopyMapping(copyContent, designSpec, outputDir);
  if (!state.isStepDone('step2')) state.markStepDone('step2', copyMap);

  // Step 3
  const html = state.isStepDone('step3')
    ? state.getStepData('step3')
    : await runHtmlGeneration(designSpec, copyMap, outputDir);
  if (!state.isStepDone('step3')) state.markStepDone('step3', { generated: true });

  // Step 4
  const imagePrompts = state.isStepDone('step4')
    ? state.getStepData('step4')
    : await runImagePrompts(designSpec, copyMap, outputDir);
  if (!state.isStepDone('step4')) state.markStepDone('step4', imagePrompts);

  // Step 5
  if (!state.isStepDone('step5')) {
    await runImageGeneration(imagePrompts, outputDir);
    state.markStepDone('step5', { generated: true });
  } else {
    console.log('  [5] Image generation: cached ✓');
  }

  // Step 6
  const { readFileSync: rf } = await import('node:fs');
  const currentHtml = rf(`${outputDir}/advertorial.html`, 'utf8');
  await runAssembly(currentHtml, imagePrompts, outputDir);
  // Assembly is always re-run (idempotent, fast) to pick up any newly generated images

  // Step 7
  let liveUrl;
  if (state.isStepDone('step7')) {
    liveUrl = state.getStepData('step7').url;
    console.log(`  [7] Deployment: cached ✓ → ${liveUrl}`);
  } else {
    liveUrl = await runDeployment(outputDir, runId);
    state.markStepDone('step7', { url: liveUrl });
  }

  console.log(`\n✅ Done!`);
  console.log(`   Live URL: ${liveUrl}`);
  console.log(`   Output:   ${outputDir}\n`);
```

- [ ] **Step 3: Run all tests again to confirm nothing broken**

```bash
node --test tests/lib/*.test.js tests/steps/*.test.js
```

Expected: all tests still pass

- [ ] **Step 4: Verify CLI --help path still works**

```bash
node run.js
```

Expected: `Usage: node run.js --copy <file.md> --reference <url>`

- [ ] **Step 5: Commit**

```bash
git add run.js
git commit -m "feat: wire full 7-step pipeline in orchestrator with resume and --force support"
```

---

## Task 14: End-to-End Smoke Test

This task verifies the pipeline runs correctly with real credentials against a real reference URL.

- [ ] **Step 1: Create a minimal test brief file**

Create `test-brief.md` in the project root:

```markdown
# Feel Better in 7 Days — Guaranteed

## The Joint Pain Breakthrough Doctors Are Calling "Remarkable"

For years, doctors told patients with chronic joint pain to "just manage it." Now a new discovery is changing everything. Clinical studies show 87% of users report significant relief within one week.

## Why Conventional Solutions Fail

Most supplements treat symptoms. This formula targets the root cause — inflammatory enzyme activity — with 3 clinically-proven compounds:

- **BioFlex Complex™** — reduces inflammation at the cellular level
- **FlexiMotion Blend** — rebuilds cartilage over time
- **Omega-7 Matrix** — lubricates joints from within

## What Real Users Are Saying

**Robert T., 71, Texas:** "I was skeptical after trying everything. But after 2 weeks I'm back on the golf course." ⭐⭐⭐⭐⭐

**Linda M., 64, Oregon:** "My doctor couldn't believe the improvement in my mobility scans." ⭐⭐⭐⭐⭐

## Claim Your 50% Introductory Discount

[YES — I Want Relief Now!] Ships same day. 60-day money-back guarantee. No questions asked.

*These statements have not been evaluated by the Food and Drug Administration. This product is not intended to diagnose, treat, cure, or prevent any disease.*
```

- [ ] **Step 2: Verify environment variables are set**

```bash
echo "ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY:0:10}..."
echo "GEMINI_API_KEY: ${GEMINI_API_KEY:0:10}..."
vercel whoami
```

Expected: both keys print partial values; `vercel whoami` returns your Vercel username

- [ ] **Step 3: Run the pipeline against a known reference advertorial**

```bash
node run.js --copy test-brief.md --reference https://www.healthline.com/nutrition/joint-supplements
```

Watch the console output. Expect to see each step logged in sequence:
```
🚀 Advertorial Pipeline
   Run ID:     a3f2b19c
   Output dir: /path/output/a3f2b19c

  [1] Design forensics: fetching reference URL...
  [1] Design forensics: analyzing with Claude...
  [1] Design forensics: done ✓
  [2] Copy mapping: analyzing with Claude...
  [2] Copy mapping: done ✓
  [3] HTML generation: generating with Claude (this may take 60s)...
  [3] HTML generation: done ✓
  [4] Image prompts: generating with Claude...
  [4] Image prompts: done ✓
  [5] Image generation: N photo slots to generate...
    Generating hero-image (16:9)...
    ...
  [6] Assembly: replacing image placeholders...
  [6] Assembly: done ✓
  [7] Deployment: preparing Vercel project...
  [7] Deployment: deploying to Vercel (vercel --yes)...
  [7] Deployment: live at https://advertorial-XXXXXXXX.vercel.app ✓

✅ Done!
   Live URL: https://advertorial-XXXXXXXX.vercel.app
```

- [ ] **Step 4: Verify the deployed page**

Open the live URL in a browser. Confirm:
- Page renders with Tailwind styles applied
- Design tokens (colors, fonts, spacing) visually match the reference URL
- All copy from `test-brief.md` is present
- At least one image is visible (not broken)
- Page is fully responsive (test at 375px and 1440px width)
- No `GENERATE:` or `GENERATE_SVG:` strings visible in page source

- [ ] **Step 5: Test resume behavior**

Kill the process during step 5 (image generation), then re-run the exact same command:

```bash
node run.js --copy test-brief.md --reference https://www.healthline.com/nutrition/joint-supplements
```

Expected: steps 1–4 log `cached ✓`, step 5 skips already-generated images, continues from where it left off

- [ ] **Step 6: Test --force flag**

```bash
node run.js --copy test-brief.md --reference https://www.healthline.com/nutrition/joint-supplements --force
```

Expected: `--force: clearing all cached state` message, then all 7 steps run fresh

- [ ] **Step 7: Commit**

```bash
git add test-brief.md
git commit -m "test: add sample brief for end-to-end smoke test"
```

---

## Self-Review Against Spec

**Spec coverage check:**

| Requirement | Task |
|---|---|
| Accepts markdown file input | Task 1 (arg parsing) |
| Accepts reference URL input | Task 1 (arg parsing) |
| Step 1: Design forensics — scrape + extract design tokens | Task 5 |
| Step 2: Copy mapping — parse markdown + map to sections | Task 6 |
| Step 3: HTML generation — full single-file HTML, Tailwind CDN, GENERATE: placeholders | Task 7 |
| Step 4: Image prompts — per-slot prompts + inline SVG for icons | Task 8 |
| Step 5: Image generation — Imagen 4 primary, Nano Banana fallback, 2s delay, skip existing | Tasks 9, 10 |
| Step 6: Assembly — replace placeholders with image paths and SVGs | Task 11 |
| Step 7: Deployment — Vercel CLI, return live URL | Task 12 |
| Resumable (skip completed steps) | Tasks 2, 13 |
| Zero npm dependencies | All tasks — only `node:` built-ins |
| Uses `claude-sonnet-4-6` | Task 3 (MODEL constant) |
| `GEMINI_API_KEY` env var | Task 9 |
| `ANTHROPIC_API_KEY` env var | Tasks 1, 3 |
| Clear progress logging | Each step module |
| CSS variables for design tokens | Task 7 (HTML generation prompt) |
| `--force` flag | Task 13 |

**Placeholder scan:** No TBDs, no "implement later", no "similar to Task N" found. All code shown in full.

**Type consistency:** `imagePrompts.slots[n].type` is `'photo'` or `'svg'` consistently across Tasks 8, 10, 11. `outputFile` is a relative string for photos and `null` for SVGs, used consistently in Tasks 9, 10, 11. `designSpec`, `copyMap` shapes are identical to the fixture JSON files used in tests.
