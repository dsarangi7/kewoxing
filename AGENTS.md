# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Read this file before you change anything. Humans can start with `README.md`.

## What this is

The public B2B marketing site for **KEWOXING** (https://kewoxing.com), a Shenzhen manufacturer of AI smart glasses. Visitors are importers, retailers and distributors who buy factory-direct or order OEM/ODM production.

The site is one static page in four languages: English (default), Chinese (`zh`), Spanish (`es`) and Hindi (`hi`). It has no framework, no bundler and no npm dependencies. It is plain HTML, CSS and JavaScript, with Python scripts that generate some files.

The brand was **Yunshang AI** until December 2026. Do not reintroduce that name anywhere, including in the pronunciation line, which was removed on purpose. Some internal names still carry the old prefix: the `YS_I18N` global, `ys-img` CSS classes, and the local folder `aimb-site`. Leave them as they are; renaming them gains nothing and risks breaking the code.

## Hosting and deployment

| Piece | Where | Notes |
| --- | --- | --- |
| Source of truth | GitHub `dsarangi7/kewoxing`, branch `main` | Renamed from `Yunshang-AI`; the old URL redirects. |
| Hosting | Cloudflare Pages project `kewoxing` | Every push to `main` deploys to production automatically. Pull requests and other branches get preview URLs. |
| Domains | `kewoxing.com` and `www.kewoxing.com` | Attached in Pages > Custom domains; Cloudflare manages their DNS records. Also served at `kewoxing.pages.dev`. |
| DNS | Cloudflare zone `kewoxing.com` (Free plan) | Nameservers `elmo.ns.cloudflare.com` and `zoe.ns.cloudflare.com`. |
| Registrar | Spaceship | Only the nameservers are set there. Do not add DNS records at Spaceship. |

Pages builds with no build command and serves the repository root as is. **Whatever is committed to `main` is what goes live**, so the generated files must be rebuilt and committed together with your source changes.

`vercel.json` is a leftover from the old Vercel hosting, and Cloudflare Pages ignores it. Do not rely on it. If you need caching or security headers, add a Cloudflare `_headers` file instead.

## File map

| Path | Edit it? | Role |
| --- | --- | --- |
| `tools/index.template.html` | **Yes** | The page template. All markup changes go here. |
| `translations.js` | **Yes** | Every piece of visible text in all four languages, as `window.YS_I18N = {en, zh, es, hi}`. Must stay valid JSON inside the assignment. |
| `main.js` | Yes | All behavior: intro scroll (eye → rotating glasses), exploded camera-lens section, product dialog, comparison table, language switch, quote form. No dependencies. |
| `style.css` | Yes | All styles. Fonts are self-hosted in `assets/fonts/`. |
| `assets/` | Yes | Product images, logo and fonts. |
| `tools/build.py` | Carefully | Builds `index.html`, `sitemap.xml` and `robots.txt`. It holds the JSON-LD (Organization, WebSite, Product, FAQPage, BreadcrumbList) and the product → image map `IMG`. |
| `tools/i18n_check.py` | Rarely | Checks that every language has exactly the same keys. |
| `index.html` | **No, generated** | Output of `build.py`. Hand edits are lost on the next build. |
| `sitemap.xml`, `robots.txt` | **No, generated** | Output of `build.py`. |
| `.github/workflows/ci.yml` | Rarely | CI runs the i18n check and `node --check` on every push and pull request. |

## How to make a change

1. Edit `tools/index.template.html`, `translations.js`, `main.js` and/or `style.css`.
2. When you add or change text, add the key in **all four languages** in `translations.js`. Never leave a language with an English placeholder unless the user says so.
3. Check the translations:
   ```bash
   python3 tools/i18n_check.py translations.js   # must end with "OK"
   node --check main.js && node --check translations.js
   ```
4. Rebuild from the repository root. The default origin is already `https://kewoxing.com`:
   ```bash
   python3 tools/build.py https://kewoxing.com
   ```
5. Preview it:
   ```bash
   python3 -m http.server 8080   # then open http://127.0.0.1:8080/ and ?lang=zh / es / hi
   ```
   Check desktop and a phone-width viewport (about 390 px), and make sure the browser console shows no errors.
6. Commit the source files **and** the regenerated `index.html`, `sitemap.xml` and `robots.txt` in the same commit. Pushing to `main` publishes the site.

## Rules

- **Brand:** the wordmark is `KEWOXING`, in capitals, in titles, the header, the footer, JSON-LD and meta tags. In running text, use `KEWOXING` too.
- **Domain:** every absolute URL (canonical, hreflang, Open Graph, JSON-LD, sitemap) must use `https://kewoxing.com`. Do not hard-code `vercel.app`, `pages.dev` or `YOUR-DOMAIN.com` URLs.
- **Product specs** come from the manufacturer's spec sheets. Do not invent, round up or "improve" specs or claims. If a value isn't on the sheet, the comparison table shows `n/a`.
- **SEO must stay intact:** one `<h1>`, meta title and description per section in `translations.js` (`meta.sections`), hreflang for `en`, `zh`, `es`, `hi` and `x-default`, valid JSON-LD. After a build, confirm that the JSON-LD blocks in `index.html` parse as JSON.
- **Copy style:** plain, factual B2B English. Avoid em dashes (the copy was edited to remove them) and marketing superlatives that the client hasn't approved.
- **Accessibility:** keep `alt` text, the `aria-label`s on the language switch and dialog, and `prefers-reduced-motion` handling in the scroll animations.
- **Performance:** the intro and lens scenes are scroll-driven, using CSS 3D and `requestAnimationFrame`. Don't add libraries such as GSAP, Three.js or React without asking first.
- **Contact details:** the email is `Szyskj22@163.com`, set in `main.js`, the template and the JSON-LD. The WhatsApp number is still the placeholder `${WHATSAPP_NUMBER}`. Replace it everywhere (`main.js`, `tools/index.template.html`, `tools/build.py`) only once the owner gives you the real number, then rebuild.
- **Secrets:** never commit API keys, tokens or `.env` files.
- **Git:** keep the history linear. Never force-push `main`.

## Known open items

- WhatsApp number placeholder (see above).
- The quote form only builds a `mailto:` or WhatsApp link. It has no backend.
- No privacy policy or terms page yet, and no legal company name or address.
- Some claims need the client's sign-off (for example "139 languages", "32MP" versus interpolated, the CACY01 weight of 172 g).
- Large PNGs (the hero is about 500 KB) could be converted to WebP or AVIF.

## Who to ask

The site owner is the client; the repo is maintained by Dibya Jyoti Sarangi (GitHub `dsarangi7`). Ask before changing the brand, the domain, the hosting, the product lineup, the contact details or any spec.
