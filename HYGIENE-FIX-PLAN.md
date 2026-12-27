# Hygiene Fix Plan for mandoob/mandoubtawseel

## Priority 1: `.Params.keywords` deprecation (LOW complexity)

**File:** `layouts/_partials/site_head.html`, line 53

**Current:**
```go
{{ with .Params.keywords }}<meta name="keywords" content="{{ delimit . ", " }}" />{{ end }}
```

**Fix:** Change to `.Keywords` (Hugo 0.169+):
```go
{{ with .Keywords }}<meta name="keywords" content="{{ delimit . ", " }}" />{{ end }}
```

**Rationale:** Hugo 0.169 deprecated `.Params.description` and `.Params.keywords` in favor of `.Description` and `.Keywords`. This is the only occurrence in this project's own templates.

---

## Priority 2: Search configuration (MEDIUM complexity)

**File:** `config/_default/params.yaml`, line 99

**Current:**
```yaml
search: false # see hugoblox.search.enable: Pagefind cannot index Preact landing blocks
```

**Decision needed:** Keep disabled or re-enable?

- **Keep disabled:** Maintains current behavior — Preact blocks only render with JS
- **Re-enable:** Would require server-rendered fallback content for crawlers

**If re-enabling:** Also need to check `hugoblox.header.search.enable` and ensure content is renderable.

**Recommendation:** Keep disabled per the existing design rationale (the site is Preact-block based with no server-rendered content for search to index).

---

## Priority 3: Content Security Policy (MEDIUM complexity)

**File:** `config/_default/params.yaml`, lines 267-270

**Current:**
```yaml
security:
  csp:
    policy: ""
    report_only: false
  frame_options: allow # deny | sameorigin | allow - allow enables iframe embedding
```

**Fix:** Add a proper CSP suitable for GitHub Pages:
```yaml
security:
  csp:
    policy: "default-src 'self'; script-src 'self' 'unsafe-inline' https://*; style-src 'self' 'unsafe-inline' https://*; img-src 'self' data:; connect-src 'self'; font-src 'self'; frame-src 'none';"
    report_only: false
  frame_options: sameorigin # deny | sameorigin | allow
```

**Rationale:** 
- `default-src 'self'` restricts to same-origin resources
- `script-src 'self' 'unsafe-inline'` allows Hugo Blox's inline script blocks
- `style-src 'self' 'unsafe-inline'` allows Tailwind/JIT CSS
- `frame-src 'none'` prevents clickjacking (since frame-options will be `sameorigin`)
- GitHub Pages requires `script-src` to allow `https://*` for external resources

---

## Priority 4: Frame options tightening (LOW complexity)

**File:** `config/_default/params.yaml`, line 270

**Current:**
```yaml
frame_options: allow
```

**Fix:** Change to `sameorigin`:
```yaml
frame_options: sameorigin
```

**Rationale:** 
- `deny` prevents all iframe embedding
- `sameorigin` allows iframes only from the same origin, preventing clickjacking from other sites
- Since we're adding a CSP with `frame-src 'none'`, `sameorigin` is the appropriate complement

---

## Priority 5: Sub-path URL handling (VERIFY - may already be fixed)

**Files to check:**
- `layouts/_partials/blox/preact-wrapper.html` - uses `relurl-deep.html`
- `.github/workflows/build.yml` - runs `normalize_url_case.mjs`

**Status:** The `relurl-deep.html` partial exists and is invoked from `preact-wrapper.html` for all block types except `map`. The build workflow already includes `normalize_url_case.mjs`. 

**Verification needed:** After build, check that Arabic URLs have consistent case and that no links 404 on the GitHub Pages sub-path.

**Note:** The measured issue "9 of 47 internal links on /مندوب-توصيل-في-دبي/ pointed at domain root" was from 2026-10-25. The `relurl-deep.html` and `normalize_url_case.mjs` scripts should have addressed this.

---

## Execution Order

1. Fix `.Params.keywords` in `site_head.html` (1 min)
2. Update CSP and frame_options in `params.yaml` (2 min)
3. Rebuild and run `seo_check.py` and `normalize_url_case.mjs --check` (5 min)
4. Verify no regressions