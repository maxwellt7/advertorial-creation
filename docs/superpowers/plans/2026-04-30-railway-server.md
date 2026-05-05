# Railway HTTP Server Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Wrap the advertorial pipeline in a hosted HTTP API so it can run on Railway without needing a local machine, accepting a markdown brief + reference URL via POST and returning a live Vercel URL when done.

**Architecture:** Extract the 7-step pipeline orchestration from `run.js` into a shared `lib/pipeline.js` module. A new `server.js` wraps it in a bare `node:http` server with an async job queue — `POST /generate` returns a `jobId` immediately, `GET /jobs/:jobId` polls progress. Railway runs the server via a Dockerfile that pre-installs the Vercel CLI globally. Step 7 gets a `VERCEL_TOKEN` env var path so it can deploy without interactive login.

**Tech Stack:** Node.js 20, `node:http` (zero new npm dependencies), Railway (Docker deploy), Vercel CLI (global install in Dockerfile)

---

## File Structure

```
lib/pipeline.js          NEW — extracts orchestration from run.js; shared by CLI + server
server.js                NEW — HTTP server: routes, job queue, auth
Dockerfile               NEW — Node 20 slim + global vercel install
railway.json             NEW — Railway project config (healthcheck, restart policy)
run.js                   MODIFY — simplified to call lib/pipeline.js
steps/07-deployment.js   MODIFY — add --token flag when VERCEL_TOKEN env var is set
tests/lib/pipeline.test.js     NEW — tests for getRunId pure function
tests/server.test.js           NEW — HTTP route tests with mock pipeline
tests/steps/07-deployment.test.js  MODIFY — add token flag test
```

---

## API Contract

```
POST /generate
  Headers:  x-api-key: <SERVER_API_KEY>   (only checked if env var is set)
  Body:     { "copy": "markdown string", "referenceUrl": "https://..." }
  Response: 202 { "jobId": "a3f2b19c" }
  Errors:   400 missing fields, 401 bad key, 400 invalid JSON

GET /jobs/:jobId
  Headers:  x-api-key: <SERVER_API_KEY>
  Response: 200 {
    "status":      "running" | "done" | "failed",
    "step":        1-7,
    "stepName":    "Design Forensics" | ... | "Deployment",
    "liveUrl":     "https://advertorial-xxx.vercel.app" | null,
    "error":       "message" | null,
    "startedAt":   "ISO string",
    "completedAt": "ISO string" | null
  }
  Errors:   404 job not found

GET /health
  Response: 200 { "status": "ok", "jobs": <count> }
```

---

## Environment Variables (Railway dashboard)

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | Claude API key |
| `GEMINI_API_KEY` | Yes | Google Imagen API key |
| `VERCEL_TOKEN` | Yes | Vercel personal access token (replaces interactive login) |
| `SERVER_API_KEY` | Recommended | Shared secret for request auth. If unset, all requests are allowed |
| `PORT` | Auto | Set by Railway automatically |

---

## Task 1: Add VERCEL_TOKEN support to Step 7

**Files:**
- Modify: `steps/07-deployment.js`
- Modify: `tests/steps/07-deployment.test.js`

- [ ] **Step 1: Add a failing test for the token flag**

Open `tests/steps/07-deployment.test.js` and add this test after the existing three:

```javascript
test('runDeployment appends --token flag when VERCEL_TOKEN is set', async () => {
  mkdirSync(TMP, { recursive: true });
  const { writeFileSync } = await import('node:fs');
  writeFileSync(join(TMP, 'advertorial.html'), '<html></html>');
  process.env.VERCEL_TOKEN = 'tok-abc123';

  let capturedCmd;
  const mockExec = (cmd) => { capturedCmd = cmd; return 'https://advertorial-test.vercel.app\n'; };

  await runDeployment(TMP, 'testrunid', mockExec);
  assert.match(capturedCmd, /--token=tok-abc123/);

  delete process.env.VERCEL_TOKEN;
  rmSync(TMP, { recursive: true });
});

test('runDeployment omits --token flag when VERCEL_TOKEN is not set', async () => {
  mkdirSync(TMP, { recursive: true });
  const { writeFileSync } = await import('node:fs');
  writeFileSync(join(TMP, 'advertorial.html'), '<html></html>');
  delete process.env.VERCEL_TOKEN;

  let capturedCmd;
  const mockExec = (cmd) => { capturedCmd = cmd; return 'https://advertorial-test.vercel.app\n'; };

  await runDeployment(TMP, 'testrunid', mockExec);
  assert.doesNotMatch(capturedCmd, /--token/);

  rmSync(TMP, { recursive: true });
});
```

- [ ] **Step 2: Run tests to confirm new tests fail**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node --test tests/steps/07-deployment.test.js
```

Expected: 3 pass, 2 fail (the two new tests)

- [ ] **Step 3: Update `steps/07-deployment.js` to include the token**

Replace the `exec` call line:
```javascript
  const output = exec('vercel --yes --prod 2>&1', { encoding: 'utf8', cwd: outputDir, shell: true });
```

With:
```javascript
  const tokenFlag = process.env.VERCEL_TOKEN ? ` --token=${process.env.VERCEL_TOKEN}` : '';
  const output = exec(`vercel --yes --prod${tokenFlag} 2>&1`, { encoding: 'utf8', cwd: outputDir, shell: true });
```

- [ ] **Step 4: Run all step 7 tests to confirm 5/5 pass**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node --test tests/steps/07-deployment.test.js
```

Expected:
```
✓ parseVercelUrl extracts URL from vercel CLI output with Production line
✓ parseVercelUrl extracts any vercel.app URL if no Production line
✓ runDeployment creates vercel.json, renames advertorial.html to index.html, returns URL
✓ runDeployment appends --token flag when VERCEL_TOKEN is set
✓ runDeployment omits --token flag when VERCEL_TOKEN is not set
ℹ pass 5
```

- [ ] **Step 5: Run full test suite to confirm no regressions (30 → 32 pass)**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node --test tests/lib/state.test.js tests/lib/claude.test.js tests/lib/scraper.test.js tests/lib/imagen.test.js tests/steps/01-design-forensics.test.js tests/steps/02-copy-mapping.test.js tests/steps/03-html-generation.test.js tests/steps/04-image-prompts.test.js tests/steps/05-image-generation.test.js tests/steps/06-assembly.test.js tests/steps/07-deployment.test.js
```

Expected: 32/32 pass

- [ ] **Step 6: Commit**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && git add steps/07-deployment.js tests/steps/07-deployment.test.js && git commit -m "feat: add VERCEL_TOKEN support to deployment step"
```

---

## Task 2: Extract Pipeline to `lib/pipeline.js`, Simplify `run.js`

**Files:**
- Create: `lib/pipeline.js`
- Create: `tests/lib/pipeline.test.js`
- Modify: `run.js`

- [ ] **Step 1: Write the failing test for `lib/pipeline.js`**

```javascript
// tests/lib/pipeline.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { getRunId } from '../../lib/pipeline.js';

test('getRunId returns 8-char hex string', () => {
  const id = getRunId('https://example.com', 'some copy');
  assert.match(id, /^[a-f0-9]{8}$/);
});

test('getRunId is deterministic — same inputs same output', () => {
  const a = getRunId('https://example.com', 'copy text');
  const b = getRunId('https://example.com', 'copy text');
  assert.equal(a, b);
});

test('getRunId changes when URL changes', () => {
  const a = getRunId('https://site-a.com', 'same copy');
  const b = getRunId('https://site-b.com', 'same copy');
  assert.notEqual(a, b);
});

test('getRunId changes when copy changes', () => {
  const a = getRunId('https://example.com', 'copy A');
  const b = getRunId('https://example.com', 'copy B');
  assert.notEqual(a, b);
});
```

- [ ] **Step 2: Run test to confirm failure**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node --test tests/lib/pipeline.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 3: Create `lib/pipeline.js`**

```javascript
// lib/pipeline.js
import { mkdirSync, readFileSync } from 'node:fs';
import { resolve } from 'node:path';
import { createHash } from 'node:crypto';
import { createState } from './state.js';
import { runDesignForensics } from '../steps/01-design-forensics.js';
import { runCopyMapping } from '../steps/02-copy-mapping.js';
import { runHtmlGeneration } from '../steps/03-html-generation.js';
import { runImagePrompts } from '../steps/04-image-prompts.js';
import { runImageGeneration } from '../steps/05-image-generation.js';
import { runAssembly } from '../steps/06-assembly.js';
import { runDeployment } from '../steps/07-deployment.js';

export function getRunId(referenceUrl, copyContent) {
  return createHash('sha256')
    .update(referenceUrl + copyContent)
    .digest('hex')
    .slice(0, 8);
}

export async function runPipeline({ copyContent, referenceUrl, force = false, onStep = () => {} }) {
  const runId = getRunId(referenceUrl, copyContent);
  const outputDir = resolve(`output/${runId}`);

  mkdirSync(outputDir, { recursive: true });
  mkdirSync(`${outputDir}/advertorial_images`, { recursive: true });

  const state = createState(outputDir);

  if (force) {
    ['step1', 'step2', 'step3', 'step4', 'step5', 'step6', 'step7'].forEach(s => state.clearStep(s));
  }

  // Step 1
  onStep(1, 'Design Forensics');
  const designSpec = state.isStepDone('step1')
    ? state.getStepData('step1')
    : await runDesignForensics(referenceUrl, outputDir);
  if (!state.isStepDone('step1')) {
    if (!designSpec) throw new Error('Step 1 returned no design spec');
    state.markStepDone('step1', designSpec);
  }

  // Step 2
  onStep(2, 'Copy Mapping');
  const copyMap = state.isStepDone('step2')
    ? state.getStepData('step2')
    : await runCopyMapping(copyContent, designSpec, outputDir);
  if (!state.isStepDone('step2')) {
    if (!copyMap) throw new Error('Step 2 returned no copy map');
    state.markStepDone('step2', copyMap);
  }

  // Step 3
  onStep(3, 'HTML Generation');
  if (!state.isStepDone('step3')) {
    await runHtmlGeneration(designSpec, copyMap, outputDir);
    state.markStepDone('step3', { generated: true });
  } else {
    console.log('  [3] HTML generation: cached ✓');
  }

  // Step 4
  onStep(4, 'Image Prompts');
  const imagePrompts = state.isStepDone('step4')
    ? state.getStepData('step4')
    : await runImagePrompts(designSpec, copyMap, outputDir);
  if (!state.isStepDone('step4')) {
    if (!imagePrompts) throw new Error('Step 4 returned no image prompts');
    state.markStepDone('step4', imagePrompts);
  }

  // Step 5
  onStep(5, 'Image Generation');
  if (!state.isStepDone('step5')) {
    await runImageGeneration(imagePrompts, outputDir);
    state.markStepDone('step5', { generated: true });
  } else {
    console.log('  [5] Image generation: cached ✓');
  }

  // Step 6
  onStep(6, 'Assembly');
  const currentHtml = readFileSync(`${outputDir}/advertorial.html`, 'utf8');
  await runAssembly(currentHtml, imagePrompts, outputDir);
  state.markStepDone('step6', { assembled: true });

  // Step 7
  onStep(7, 'Deployment');
  let liveUrl;
  if (state.isStepDone('step7')) {
    liveUrl = state.getStepData('step7').url;
    console.log(`  [7] Deployment: cached ✓ → ${liveUrl}`);
  } else {
    liveUrl = await runDeployment(outputDir, runId);
    state.markStepDone('step7', { url: liveUrl });
  }

  return { liveUrl, outputDir, runId };
}
```

- [ ] **Step 4: Run pipeline tests to confirm 4/4 pass**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node --test tests/lib/pipeline.test.js
```

Expected: 4/4 pass

- [ ] **Step 5: Rewrite `run.js` to use `lib/pipeline.js`**

Replace the entire content of `run.js` with:

```javascript
// run.js
import { readFileSync, existsSync } from 'node:fs';
import { resolve } from 'node:path';
import { runPipeline, getRunId } from './lib/pipeline.js';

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

  console.log(`\n🚀 Advertorial Pipeline`);
  console.log(`   Run ID:     ${runId}`);
  console.log(`   Reference:  ${args.reference}\n`);

  const { liveUrl, outputDir } = await runPipeline({
    copyContent,
    referenceUrl: args.reference,
    force: args.force
  });

  console.log(`\n✅ Done!`);
  console.log(`   Live URL: ${liveUrl}`);
  console.log(`   Output:   ${outputDir}\n`);
}

main().catch(err => { console.error(err.message); process.exit(1); });
```

- [ ] **Step 6: Verify CLI still works**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node run.js
```

Expected: `Usage: node run.js --copy <file.md> --reference <url>`

- [ ] **Step 7: Run full test suite (32 pass + 4 new = 36)**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node --test tests/lib/state.test.js tests/lib/claude.test.js tests/lib/scraper.test.js tests/lib/imagen.test.js tests/lib/pipeline.test.js tests/steps/01-design-forensics.test.js tests/steps/02-copy-mapping.test.js tests/steps/03-html-generation.test.js tests/steps/04-image-prompts.test.js tests/steps/05-image-generation.test.js tests/steps/06-assembly.test.js tests/steps/07-deployment.test.js
```

Expected: 36/36 pass

- [ ] **Step 8: Commit**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && git add lib/pipeline.js tests/lib/pipeline.test.js run.js && git commit -m "refactor: extract pipeline orchestration to lib/pipeline.js"
```

---

## Task 3: Build `server.js` HTTP API

**Files:**
- Create: `server.js`
- Create: `tests/server.test.js`

- [ ] **Step 1: Write the failing tests**

```javascript
// tests/server.test.js
import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';
import { createApp } from '../server.js';

// Mock pipeline that completes instantly
const mockPipeline = async ({ onStep }) => {
  onStep(1, 'Design Forensics');
  onStep(7, 'Deployment');
  return { liveUrl: 'https://advertorial-test.vercel.app', outputDir: '/tmp/test', runId: 'abc12345' };
};

// Slow mock that stays in "running" state long enough to poll
const slowMockPipeline = async ({ onStep }) => {
  onStep(1, 'Design Forensics');
  await new Promise(r => setTimeout(r, 50));
  onStep(7, 'Deployment');
  return { liveUrl: 'https://advertorial-slow.vercel.app', outputDir: '/tmp/test', runId: 'slow1234' };
};

let server, baseUrl;

before(async () => {
  const app = createApp(mockPipeline);
  server = app.server;
  await new Promise(resolve => server.listen(0, resolve));
  const { port } = server.address();
  baseUrl = `http://localhost:${port}`;
});

after(() => new Promise(resolve => server.close(resolve)));

test('GET /health returns 200 with status ok', async () => {
  const res = await fetch(`${baseUrl}/health`);
  assert.equal(res.status, 200);
  const body = await res.json();
  assert.equal(body.status, 'ok');
  assert.equal(typeof body.jobs, 'number');
});

test('POST /generate returns 202 with jobId', async () => {
  const res = await fetch(`${baseUrl}/generate`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ copy: '# Test\nSome copy', referenceUrl: 'https://example.com' })
  });
  assert.equal(res.status, 202);
  const body = await res.json();
  assert.ok(body.jobId, 'should return jobId');
  assert.match(body.jobId, /^[a-zA-Z0-9-]+$/);
});

test('POST /generate returns 400 when copy is missing', async () => {
  const res = await fetch(`${baseUrl}/generate`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ referenceUrl: 'https://example.com' })
  });
  assert.equal(res.status, 400);
  const body = await res.json();
  assert.ok(body.error);
});

test('POST /generate returns 400 when referenceUrl is missing', async () => {
  const res = await fetch(`${baseUrl}/generate`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ copy: '# Test copy' })
  });
  assert.equal(res.status, 400);
});

test('POST /generate returns 400 for invalid JSON body', async () => {
  const res = await fetch(`${baseUrl}/generate`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: 'not json at all'
  });
  assert.equal(res.status, 400);
});

test('GET /jobs/:jobId returns job state', async () => {
  const createRes = await fetch(`${baseUrl}/generate`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ copy: '# Brief', referenceUrl: 'https://example.com' })
  });
  const { jobId } = await createRes.json();

  const statusRes = await fetch(`${baseUrl}/jobs/${jobId}`);
  assert.equal(statusRes.status, 200);
  const job = await statusRes.json();
  assert.ok(['running', 'done'].includes(job.status));
  assert.ok(typeof job.step === 'number');
  assert.ok(job.startedAt);
});

test('GET /jobs/:jobId eventually shows done with liveUrl', async () => {
  const createRes = await fetch(`${baseUrl}/generate`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ copy: '# Brief', referenceUrl: 'https://example.com' })
  });
  const { jobId } = await createRes.json();

  // Poll until done (mock is fast, should complete in <100ms)
  let job;
  for (let i = 0; i < 20; i++) {
    await new Promise(r => setTimeout(r, 10));
    const res = await fetch(`${baseUrl}/jobs/${jobId}`);
    job = await res.json();
    if (job.status !== 'running') break;
  }
  assert.equal(job.status, 'done');
  assert.equal(job.liveUrl, 'https://advertorial-test.vercel.app');
});

test('GET /jobs/nonexistent returns 404', async () => {
  const res = await fetch(`${baseUrl}/jobs/doesnotexist`);
  assert.equal(res.status, 404);
});

test('returns 401 when SERVER_API_KEY is set and key is wrong', async () => {
  process.env.SERVER_API_KEY = 'secret-key-123';
  const res = await fetch(`${baseUrl}/health`, {
    headers: { 'x-api-key': 'wrong-key' }
  });
  assert.equal(res.status, 401);
  delete process.env.SERVER_API_KEY;
});

test('returns 200 when SERVER_API_KEY is set and key is correct', async () => {
  process.env.SERVER_API_KEY = 'secret-key-123';
  const res = await fetch(`${baseUrl}/health`, {
    headers: { 'x-api-key': 'secret-key-123' }
  });
  assert.equal(res.status, 200);
  delete process.env.SERVER_API_KEY;
});

test('unknown route returns 404', async () => {
  const res = await fetch(`${baseUrl}/unknown`);
  assert.equal(res.status, 404);
});
```

- [ ] **Step 2: Run tests to confirm failure**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node --test tests/server.test.js
```

Expected: `ERR_MODULE_NOT_FOUND`

- [ ] **Step 3: Create `server.js`**

```javascript
// server.js
import { createServer } from 'node:http';
import { randomUUID } from 'node:crypto';
import { fileURLToPath } from 'node:url';
import { runPipeline } from './lib/pipeline.js';

function authenticate(req) {
  const key = process.env.SERVER_API_KEY;
  if (!key) return true;
  return req.headers['x-api-key'] === key;
}

async function parseBody(req) {
  return new Promise((resolve, reject) => {
    let data = '';
    req.on('data', chunk => { data += chunk; });
    req.on('end', () => {
      try { resolve(JSON.parse(data)); }
      catch { reject(new Error('Invalid JSON')); }
    });
    req.on('error', reject);
  });
}

function respond(res, status, body) {
  res.writeHead(status, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(body));
}

export function createApp(pipeline = runPipeline) {
  const jobs = new Map();

  const server = createServer(async (req, res) => {
    if (!authenticate(req)) {
      return respond(res, 401, { error: 'Unauthorized' });
    }

    // GET /health
    if (req.method === 'GET' && req.url === '/health') {
      return respond(res, 200, { status: 'ok', jobs: jobs.size });
    }

    // POST /generate
    if (req.method === 'POST' && req.url === '/generate') {
      let body;
      try { body = await parseBody(req); }
      catch { return respond(res, 400, { error: 'Invalid JSON body' }); }

      const { copy, referenceUrl } = body ?? {};
      if (!copy || !referenceUrl) {
        return respond(res, 400, { error: 'copy and referenceUrl are required' });
      }

      const jobId = randomUUID().replace(/-/g, '').slice(0, 8);
      const job = {
        status: 'running',
        step: 0,
        stepName: 'Starting',
        liveUrl: null,
        error: null,
        startedAt: new Date().toISOString(),
        completedAt: null
      };
      jobs.set(jobId, job);

      pipeline({
        copyContent: copy,
        referenceUrl,
        onStep(step, name) {
          job.step = step;
          job.stepName = name;
        }
      }).then(({ liveUrl }) => {
        job.status = 'done';
        job.liveUrl = liveUrl;
        job.completedAt = new Date().toISOString();
      }).catch(err => {
        job.status = 'failed';
        job.error = err.message;
        job.completedAt = new Date().toISOString();
      });

      return respond(res, 202, { jobId });
    }

    // GET /jobs/:jobId
    const jobMatch = req.url?.match(/^\/jobs\/([a-zA-Z0-9-]+)$/);
    if (req.method === 'GET' && jobMatch) {
      const job = jobs.get(jobMatch[1]);
      if (!job) return respond(res, 404, { error: 'Job not found' });
      return respond(res, 200, job);
    }

    respond(res, 404, { error: 'Not found' });
  });

  return { server, jobs };
}

// Only start when run directly (not when imported by tests)
const __filename = fileURLToPath(import.meta.url);
if (process.argv[1] === __filename) {
  const PORT = process.env.PORT || 3000;
  const { server } = createApp();
  server.listen(PORT, () => console.log(`Server running on port ${PORT}`));
}
```

- [ ] **Step 4: Run server tests to confirm 11/11 pass**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node --test tests/server.test.js
```

Expected: 11/11 pass

- [ ] **Step 5: Run full test suite (36 + 11 = 47)**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && node --test tests/lib/state.test.js tests/lib/claude.test.js tests/lib/scraper.test.js tests/lib/imagen.test.js tests/lib/pipeline.test.js tests/steps/01-design-forensics.test.js tests/steps/02-copy-mapping.test.js tests/steps/03-html-generation.test.js tests/steps/04-image-prompts.test.js tests/steps/05-image-generation.test.js tests/steps/06-assembly.test.js tests/steps/07-deployment.test.js tests/server.test.js
```

Expected: 47/47 pass

- [ ] **Step 6: Commit**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && git add server.js tests/server.test.js && git commit -m "feat: HTTP server with async job queue for hosted pipeline"
```

---

## Task 4: Dockerfile + Railway Config

**Files:**
- Create: `Dockerfile`
- Create: `railway.json`
- Modify: `.gitignore` (add `.railway`)

No automated tests for these — verified by successful Railway deploy.

- [ ] **Step 1: Create `Dockerfile`**

```dockerfile
FROM node:20-slim

# Install Vercel CLI globally so step 7 can run `vercel --yes --prod`
RUN npm install -g vercel

WORKDIR /app

# Copy only what's needed to run the server (not tests/docs)
COPY package.json .
COPY run.js .
COPY server.js .
COPY lib/ lib/
COPY steps/ steps/

# Create output directory (pipeline writes here)
RUN mkdir -p output

EXPOSE 3000

CMD ["node", "server.js"]
```

- [ ] **Step 2: Create `railway.json`**

```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "DOCKERFILE"
  },
  "deploy": {
    "healthcheckPath": "/health",
    "healthcheckTimeout": 30,
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 3
  }
}
```

- [ ] **Step 3: Update `.gitignore` to exclude Railway local config**

Add `.railway` to the existing `.gitignore`:

```
output/
.env
node_modules/
.railway
```

- [ ] **Step 4: Verify Docker build locally (optional but recommended)**

If you have Docker installed:
```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && docker build -t advertorial-pipeline . && echo "Build successful"
```

Expected: `Build successful` (takes ~30s — installing Vercel CLI)

If you don't have Docker, skip to Step 5.

- [ ] **Step 5: Commit**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation" && git add Dockerfile railway.json .gitignore && git commit -m "feat: Dockerfile and Railway config for hosted deployment"
```

---

## Task 5: Deploy to Railway

This task is manual — no code changes. Follow these steps in order.

- [ ] **Step 1: Get a Vercel personal access token**

Go to https://vercel.com/account/tokens → Create token → name it `advertorial-pipeline-railway` → copy the value. You'll paste it in Step 3.

- [ ] **Step 2: Install Railway CLI (if not already installed)**

```bash
npm install -g @railway/cli
railway login
```

Verify: `railway whoami` should print your account.

- [ ] **Step 3: Create a new Railway project and link it**

```bash
cd "/Users/maxmayes/Maxwellmayes Dropbox/Maxwell Mayes/01. Professional/02. AI Tools/Advertorial Creation"
railway init
```

When prompted: create a new project, name it `advertorial-pipeline`.

- [ ] **Step 4: Set environment variables on Railway**

```bash
railway variables set ANTHROPIC_API_KEY=<your-anthropic-key>
railway variables set GEMINI_API_KEY=<your-gemini-key>
railway variables set VERCEL_TOKEN=<token-from-step-1>
railway variables set SERVER_API_KEY=<choose-a-random-secret-string>
```

Verify all four are set:
```bash
railway variables
```

Expected: all four vars listed.

- [ ] **Step 5: Deploy**

```bash
railway up --detach
```

Railway will build the Dockerfile and start the server. Takes ~2 minutes (installing Vercel CLI during build).

- [ ] **Step 6: Get your server URL**

```bash
railway domain
```

If no domain is assigned yet, go to the Railway dashboard → your project → Settings → Networking → Generate Domain. Your URL will be something like `advertorial-pipeline-production.up.railway.app`.

- [ ] **Step 7: Verify the server is running**

```bash
curl https://<your-railway-url>/health
```

Expected: `{"status":"ok","jobs":0}`

- [ ] **Step 8: Run an end-to-end test against the live server**

```bash
# Submit a job
curl -X POST https://<your-railway-url>/generate \
  -H "Content-Type: application/json" \
  -H "x-api-key: <your-SERVER_API_KEY>" \
  -d '{
    "copy": "# Test Advertorial\n\nThis is a test brief with some copy about a health product.\n\n## Testimonials\n\n**John D.** \"It worked great!\" ⭐⭐⭐⭐⭐\n\n[Order Now]\n\n*These statements have not been evaluated by the FDA.*",
    "referenceUrl": "https://www.healthline.com/nutrition/joint-supplements"
  }'
```

Expected: `{"jobId":"xxxxxxxx"}`

```bash
# Poll status (replace with your jobId)
curl https://<your-railway-url>/jobs/<jobId> \
  -H "x-api-key: <your-SERVER_API_KEY>"
```

Poll every 30 seconds. After 3–5 minutes, expected:
```json
{
  "status": "done",
  "step": 7,
  "stepName": "Deployment",
  "liveUrl": "https://advertorial-xxxxxxxx.vercel.app",
  "error": null,
  "startedAt": "...",
  "completedAt": "..."
}
```

- [ ] **Step 9: Open the live URL in a browser**

Visit `liveUrl` from the response. Verify:
- Page renders with design tokens from the reference URL
- All copy from the brief is present
- At least one image is visible
- Page is responsive at mobile width

---

## Self-Review

**Spec coverage:**

| Requirement | Task |
|---|---|
| Runs without local machine | Tasks 3–5 (server + Railway) |
| Accepts POST with copy + referenceUrl | Task 3 |
| Returns job ID immediately (non-blocking) | Task 3 |
| Polls for status | Task 3 |
| VERCEL_TOKEN replaces interactive login | Task 1 |
| Pipeline logic shared between CLI and server | Task 2 |
| Railway deployment config | Task 4 |
| Auth via SERVER_API_KEY | Task 3 |
| Zero new npm dependencies | All tasks — only node: built-ins |
| All existing tests still pass | Tasks 1, 2, 3 each run full suite |

**Placeholder scan:** No TBDs or "implement later" found. All code is complete.

**Type consistency:**
- `runPipeline({ copyContent, referenceUrl, force, onStep })` — used identically in `lib/pipeline.js`, `run.js`, and `server.js`
- `onStep(stepNumber: number, stepName: string)` — consistent across all usages
- `{ liveUrl, outputDir, runId }` return shape — consistent between `lib/pipeline.js` and all callers
