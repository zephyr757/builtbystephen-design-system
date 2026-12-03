# BBS Skill — Quick Invocation for Claude

**When to use:** Any design, prototype, slide, doc, or HTML artifact tagged "Built by Stephen" or using this project's tokens.

## 1 — Always do this first

```html
<link rel="stylesheet" href="styles.css">  <!-- imports tokens/bbs-tokens.css + fonts -->
<body class="bbs theme-labradorite">  <!-- or theme-opalite / theme-jadeite / theme-quartz -->
```

## 2 — Three laws (don't break)

1. **Jadeite heart or don't ship.** The built by [heart] stephen lockup links to `https://builtbystephen.me`. The `.bbs-heart` utility (from `tokens/bbs-tokens.css`) renders the neon jadeite mark, tinted via `--bbs-heart`: OG `#3bc3a6` on opalite, electric `#04ffb2` on labradorite and jadeite — auto-bound per theme. Size variants: `--lg` (0.95em), `--xl` (1.05em), `--hero` (0.9em, heavy glow — for page-title lockups), `--display` (3em — for standalone specimens). Never a red/blue/purple/orange heart.
2. **Poppins 300–600 only, via semantic weight tokens.** Never 100, 200, or 700+. Ultra-thin disappears on glass. Use `--bbs-weight-display` / `--bbs-weight-title` / `--bbs-weight-heading` / `--bbs-weight-subheading` / `--bbs-weight-body` / `--bbs-weight-emphasis` — the ladder leans light for display and firms up for UI. See README for the full table.
3. **Use semantic tokens.** `var(--bbs-text)`, `var(--bbs-surface)`, `var(--bbs-primary)` — never hardcode hex. If you do, the theme switch breaks.

## 3 — Component recipes

### Glass card (Tier 1 · Planar architectural glass)
```css
.bbs-card {
  background: var(--bbs-glass-pane-bg);
  backdrop-filter: blur(var(--bbs-blur-strong));
  border: 1px solid var(--bbs-glass-pane-border);
  border-radius: var(--bbs-radius-xl);
  padding: var(--bbs-space-7);
  box-shadow: var(--bbs-glass-pane-shadow);
}
```

### Primary CTA (Tier 2 · Domed cabochon glass)
```css
.bbs-cta {
  position: relative;
  overflow: hidden;
  background: var(--bbs-glass-primary-bg);
  color: var(--bbs-glass-primary-ink);
  border: 1px solid var(--bbs-glass-primary-border);
  padding: var(--bbs-space-4) var(--bbs-space-6);
  border-radius: var(--bbs-radius-pill);
  font-weight: var(--bbs-weight-emphasis);
  box-shadow: var(--bbs-glass-primary-shadow);
  transition: transform 0.2s var(--bbs-spring), box-shadow var(--bbs-transition-fast);
}
.bbs-cta::before {
  content: '';
  position: absolute;
  inset: 2px 12px auto 12px;
  height: 44%;
  border-radius: var(--bbs-radius-pill);
  background: var(--bbs-glass-specular);
  pointer-events: none;
}
.bbs-cta:hover { transform: translateY(-3px) scale(1.02); }
```

### Floating glass dock (built-in primitive)
```html
<div class="bbs-dock" role="toolbar" aria-label="Quick actions">
  <button class="bbs-dock-icon active" aria-label="Home">…</button>
  <button class="bbs-dock-icon" aria-label="Notes">…</button>
  <a class="bbs-dock-cta" href="#connect">Connect Now</a>
</div>
```

### Chip / pill
```css
.bbs-chip {
  background: var(--bbs-surface-soft);
  border: 1px solid var(--bbs-border-soft);
  border-radius: var(--bbs-radius-pill);
  padding: var(--bbs-space-3) var(--bbs-space-5);
  font-size: var(--bbs-fs-xs);
}
```

### Signature lockup
`.bbs-signature` is built into the tokens — it draws the "built by" and "stephen" wordmarks itself, so the heart is the only child. Don't add text inside it.
```html
<a href="https://builtbystephen.me" class="bbs-signature" aria-label="built by stephen">
  <span class="bbs-heart"></span>
</a>
```
Modifiers: `--jade` (all jadeite, hero moments), `--solid` (one color), `--sm` / `--md` / `--lg` / `--xl`.

Plain-text alternative for small footers (no `.bbs-signature` class):
```html
<a href="https://builtbystephen.me">built by <span class="bbs-heart"></span> stephen</a>
```

### Stone textures (lapis + fluorite)
```html
<!-- Lapis: .bbs-lapis adds a bottom scrim + text-shadow; keep copy low -->
<div class="bbs-lapis">…</div>

<!-- Fluorite: type always on a glass panel over the stone -->
<div class="bbs-fluorite">
  <div class="bbs-card">…</div>
</div>
```
Rules: one stone per view; hero / feature card / deep panel, never wallpaper; labradorite + opalite only. Both lift on hover only when the element is a link, button or `[tabindex]`. For flat lapis (type, borders) use `var(--bbs-accent-calm)` — it resolves to the legible lapis value per theme.

## 4 — Theme toggle (copy-paste)

```js
const KEY = 'bbs-theme';
const body = document.body;
// The four themes, in cycle order: Labradorite (dark) → Opalite (light) → Jadeite (monochrome) → Quartz (evidence/print/e-reader).
const THEMES = ['theme-labradorite', 'theme-opalite', 'theme-jadeite', 'theme-quartz'];
const apply = (t) => {
  // Strip ANY theme-* class so stale/renamed values can't stick around.
  [...body.classList].forEach((c) => c.startsWith('theme-') && body.classList.remove(c));
  body.classList.add(t);
  try { localStorage.setItem(KEY, t); } catch {}
};
const saved = localStorage.getItem(KEY);
apply(THEMES.includes(saved)
  ? saved
  : (matchMedia('(prefers-color-scheme: dark)').matches ? 'theme-labradorite' : 'theme-opalite'));

document.getElementById('theme-toggle')?.addEventListener('click', () => {
  const cur = THEMES.find((c) => body.classList.contains(c)) || THEMES[0];
  apply(THEMES[(THEMES.indexOf(cur) + 1) % THEMES.length]);
});
addEventListener('keydown', (e) => {
  if ((e.metaKey || e.ctrlKey) && e.shiftKey && e.key.toLowerCase() === 't') {
    e.preventDefault();
    document.getElementById('theme-toggle')?.click();
  }
});

// Optional Opalite glass tint picker (active only in .theme-opalite; --bbs-heart stays Jadeite)
const TINT_KEY = 'bbs-opalite-tint';
const TINTS = ['jadeite', 'pink', 'celestite'];
const applyTint = (tint) => {
  const next = TINTS.includes(tint) ? tint : 'jadeite';
  body.dataset.opaliteTint = next;
  document.querySelectorAll('.bbs-tint-dot').forEach((dot) => {
    const on = dot.dataset.tint === next;
    dot.classList.toggle('active', on);
    dot.setAttribute('aria-pressed', String(on));
  });
  try { localStorage.setItem(TINT_KEY, next); } catch {}
};
applyTint(localStorage.getItem(TINT_KEY) || 'jadeite');
document.querySelectorAll('.bbs-tint-dot').forEach((dot) => {
  dot.addEventListener('click', () => applyTint(dot.dataset.tint));
});
```

## 5 — Before ship, check

- [ ] Jadeite heart present in signature, links to `builtbystephen.me`
- [ ] All four themes work (cycle labradorite → opalite → jadeite → quartz and scan)
- [ ] If evidence/print/e-reader (`theme-quartz`): verify grayscale/print preview, tabular numerals, semantic landmarks, and color+label+border status badges (never color alone)
- [ ] No hardcoded hex in components — semantic tokens only
- [ ] Poppins weights all ≥ 300 and ≤ 600, via `--bbs-weight-*` semantic tokens (display/title/heading/subheading/body/emphasis)
- [ ] Focus rings visible on all interactive elements
- [ ] Touch targets ≥ 44px on mobile
- [ ] Reduced motion: transitions honor `prefers-reduced-motion`
- [ ] Voice: friendly, lowercase, no corporate filler

If any of these fail, fix before calling the work done.
