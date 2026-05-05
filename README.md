# Advertorial Creation Tool

Give it a copy brief and a reference URL. It builds a fully-designed, image-populated advertorial page and deploys it live — automatically.

---

## What It Does

1. Scrapes the reference URL and extracts its design system (colors, fonts, layout, sections)
2. Maps your copy brief to the page structure
3. Generates a complete HTML advertorial that matches the reference design
4. Creates and generates images for every photo slot
5. Assembles everything and deploys a live URL to Vercel

**Input:** a markdown brief + a URL you want to match the look of  
**Output:** a live link like `https://advertorial-a3f2b19c.vercel.app`

---

## One-Time Setup

You need three things installed and configured before your first run.

### 1. Node.js 20+
Check if you have it:
```bash
node --version
```
If not, download from [nodejs.org](https://nodejs.org).

### 2. Vercel CLI
```bash
npm install -g vercel
vercel login
```
Log in with the team Vercel account. Verify it worked:
```bash
vercel whoami
```

### 3. API Keys
Add these to your terminal profile (`~/.zshrc` on Mac):
```bash
export ANTHROPIC_API_KEY=your-key-here
export GEMINI_API_KEY=your-key-here
```
Then run `source ~/.zshrc` to apply.

> Ask Max for the team API keys.

---

## Running It

```bash
cd "/path/to/Advertorial Creation"

node run.js --copy your-brief.md --reference https://example.com/target-page
```

That's it. The terminal will show progress through each step. A successful run ends with:

```
✅ Done!
   Live URL: https://advertorial-a3f2b19c.vercel.app
   Output:   ./output/a3f2b19c
```

---

## Writing a Brief

Create a `.md` file with your copy. Use this structure:

```markdown
# Main Headline

## Sub-headline or Section Title

Body paragraph copy goes here. Write naturally — the tool maps it to the right sections.

## Another Section

- Bullet point benefit
- Bullet point benefit
- Bullet point benefit

## Testimonials

**Name, Age, Location:** "Quote text here." ⭐⭐⭐⭐⭐

## Call to Action

[Button Text Here]

*Legal disclaimer copy in italics at the bottom.*
```

See `test-brief.md` for a complete example.

---

## Picking a Reference URL

The reference URL is the page whose **design** gets replicated. The tool copies layout, colors, fonts, and structure — not the copy.

Good choices:
- A competitor advertorial with a design you like
- A high-converting landing page in the same niche
- Any well-structured supplement or health product page

The URL just needs to be publicly accessible (not behind a login).

---

## If a Run Gets Interrupted

The pipeline saves progress after each step. Just re-run the same command — it picks up where it left off:

```bash
node run.js --copy your-brief.md --reference https://example.com/target-page
```

To start completely fresh:
```bash
node run.js --copy your-brief.md --reference https://example.com/target-page --force
```

---

## Output Files

Each run creates a folder at `output/<run-id>/`:

```
output/a3f2b19c/
├── advertorial.html        ← the final page
├── design-spec.json        ← extracted design tokens
├── copy-map.json           ← your copy mapped to sections
├── image-prompts.json      ← prompts used to generate images
└── advertorial_images/     ← all generated images
```

---

## Troubleshooting

**Reference URL fails with 403 or timeout**  
The site is blocking scrapers. Try a different page on the same domain or a similar competitor page.

**Some images didn't generate**  
Imagen has rate limits. Re-run the same command — it skips already-generated images and only retries the failed ones.

**Step 3 takes a long time (60–90 seconds)**  
Normal. Claude is writing a full production HTML file. Let it run.

**Vercel prompts for input during deploy**  
Run `vercel whoami` first to confirm you're logged in.
