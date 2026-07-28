# WebForge Desktop 4.4.5

WebForge is a local visual website editor with AI-authored multi-page generation, public-site import, safe whole-page redesign, responsive editing and project export. In AI mode, the selected model writes the actual HTML and CSS; WebForge then validates safety, quality and structural originality before saving the project.

## 4.4.5 advanced integrations, motion and structural originality

WebForge 4.4.5 can treat Google Maps, public Facebook Page timelines and authored graphical motion as first-class AI page systems. The New AI Website dialog now has explicit controls for a map location, public Facebook Page URL and motion level. Prompt-based detection remains available. The generated code uses responsive iframe wrappers, accessible titles, lazy loading, visible fallback links, inline SVG or canvas scenes, progressive-enhancement JavaScript and reduced-motion handling. Unknown remote iframe hosts, fake feed cards and animation that hides primary content are rejected. Accepted projects include `data/advanced-experience-report.json`. See `docs\WEBFORGE_4.4.5_ADVANCED_INTEGRATIONS_AND_MOTION.md`.


WebForge 4.4.5 prevents the AI from repeatedly returning the same split hero, rounded navigation and three-card marketing layout with different colours and wording. Every new AI project receives a binding composition contract selected from fifteen materially different families, including poster-led, editorial-index, cinematic-sequence, technical-schematic, masonry-catalogue, timeline-narrative, command-dashboard, immersive-gallery, magazine-collage, route-map, minimal-monolith, social-stream, geographic-explorer, broadcast-hub and kinetic-exhibition.

The gate validates semantic structure, page-to-page variation, stylesheet depth and comparison with the previous twelve accepted AI projects. It rejects stock demonstration copy, generic stacked marketing structures and projects with 70% or greater structural overlap. Renaming classes is not enough to bypass the check because semantic element order is included in the fingerprint. Accepted projects include `data/originality-report.json`.

The optional built-in fallback remains available for provider or transport failures, but it is deliberately blocked when an AI result fails originality validation. A generic result now produces a clear error rather than silently reverting to the basic template. See `docs\WEBFORGE_4.4.4_ORIGINALITY_GATE.md`.

## 4.4.3 AI-authored generation and safe redesign

When **Use the configured AI model** is enabled, the selected model writes each page’s actual HTML structure and the shared CSS design system. Whole-page redesigns use a factual/media dossier, require a complete visible document, preserve local image paths, retry one invalid model response, and refuse to replace the current page when the result is blank, truncated or structurally shallow.

## 4.4.2 prompt fidelity and website import repair

WebForge 4.4.2 fixes a renderer class-name collision that could make very different prompts collapse into the same page structure. Hero, header and generated-art profile classes are now namespaced and generated motifs are scoped to their own component. The builder now reliably produces distinct industrial, editorial, bento, cinematic, dashboard and other compositions.

The rendered website importer also fixes the `Script failed to execute` capture error and automatically falls back to original HTML when a public website prevents rendered capture.

## AI Site Architect

Choose **New → Build a complete website** and describe the site, style, page count and optional reference URL. The workflow supports local Ollama, OpenAI, and OpenAI-compatible local servers. High-quality mode performs a second critique/refinement pass. If the provider is unavailable, an optional built-in planning engine can still produce an editable website.

Requests such as a Facebook-style community site or Netflix-style streaming catalogue create an original interface in that broad category. WebForge does not copy brand logos, proprietary artwork or imply affiliation.

## Free asset discovery

When enabled, WebForge searches Openverse and Wikimedia Commons, downloads supported Public Domain, CC0, CC BY and CC BY-SA images, and writes `assets/ai/LICENSES.json` plus `assets/ai/ATTRIBUTIONS.md`. Licence metadata must still be verified before publishing.

## Update an existing website from its URL

1. Choose **New**.
2. Select **Update an existing website**.
3. Paste the public website address.
4. Choose **Check website** to inspect its title, description, text, image count, stylesheets and same-site links.
5. Choose how many linked pages to copy.
6. Keep **Rendered page** selected for modern JavaScript-driven websites, or choose raw HTML for a quicker import.
7. Confirm that you own the website or have permission to copy and update it.
8. Select **Import and update website**.

WebForge creates a new project under `Documents\WebForge Projects`, opens it in the visual editor and, when selected, opens the optional AI assistant with a whole-page redesign brief already filled in.

### What the URL importer copies

- Server-rendered and JavaScript-rendered homepage markup
- Original visible text, headings and metadata
- Same-site pages discovered through normal navigation links
- Images, responsive `srcset` images and lazy-loaded images
- Stylesheets, imported CSS and CSS background images
- Web-font files referenced by CSS
- Scripts and basic JavaScript module dependencies
- Icons, video/audio assets and linked files where practical
- Existing Google Maps and other iframe embed URLs
- Existing internal links rewritten to the copied local pages

A source inventory is stored at:

```text
.promptforge\source-content.json
```

A detailed resource report is stored at:

```text
.promptforge\website-import-report.json
```

The hidden `.promptforge` name remains for backwards compatibility with projects created before the WebForge rename.

### AI redesign handoff

The default redesign brief asks the model to:

- Preserve factual business information
- Preserve names, services, contact details and useful links
- Reuse imported local image paths
- Improve visual hierarchy and accessibility
- Improve desktop, tablet and mobile layouts
- Avoid inventing unrelated photographs
- Keep important forms and functionality connected

The imported website remains fully editable without AI. When AI is enabled, review the brief and select **Apply AI change**. WebForge sends the current page only when that button is pressed.

## Import boundaries

The importer is intended for websites you own or are authorised to update. It does not bypass:

- Logins or private member areas
- Paywalls
- CAPTCHAs and bot protection
- Access restrictions
- Server-side databases
- Hosted shopping carts and payment processing
- Booking backends
- Server-side form handlers

Those integrations may remain linked to their original service or require manual reconnection. Resources that cannot be copied are listed in the import report and remain remotely linked where possible.

## Import safety

- Only HTTP and HTTPS addresses are accepted.
- Localhost, loopback and private-network targets are blocked from URL import.
- Redirects are checked before the rendered page is opened.
- Remote pages are rendered in a hidden sandboxed Electron window with Node integration disabled.
- Popups and page-driven navigation are blocked during capture.
- Each file, the complete import, page count and file count have safety limits.
- Imported Content Security Policy and integrity attributes are removed from the local copy when they would prevent rewritten local assets from loading.
- Imported scripts remain paused in the visual editing canvas and run only through **Run site** or after export.

For a local development website or intranet, use **Open** and select its folder rather than the public-URL importer.

## Main editor features

- Standalone Electron desktop editor with no localhost editor server or external browser tab
- Open existing website folders directly
- Safe website ZIP import and export
- Public-URL website import and AI redesign handoff
- Multi-page file management
- True 1440 px desktop, 820 px tablet and 390 px mobile previews
- Per-breakpoint visual styling and automatic responsive repair
- Website Light, System and Dark appearance editing
- Inline text editing and installed Windows font browser
- Text colours that override nested imported text styles when requested
- Direct element movement, keyboard nudging and eight resize handles
- Resizable, hideable and swappable editor panels
- Independent left-panel and inspector scrolling
- Image replacement, crop, focal positioning and drag insertion
- Layers, assets, files, local JSON collections and reusable components
- HTML, CSS, JavaScript, JSON, text and PHP source editing
- Custom widgets, chatbots, analytics and code snippets
- SEO, Open Graph, structured data, accessibility and quality audit
- Optional Ollama, OpenAI and OpenAI-compatible AI assistance
- Automatic local-model dropdowns for Ollama and compatible local servers

See `docs\FEATURE_MATRIX.md` for the implementation matrix.

## Run the source version

Requires Node.js and npm:

```powershell
npm install
npm start
```

## Run tests

On Windows:

```text
build\run-tests.bat
```

Cross-platform focused tests:

```text
node --test tests\*.test.js
python tests\website_update_e2e.py
```

## Build the portable Windows application

```powershell
powershell -ExecutionPolicy Bypass -File build\build-portable.ps1
```

Output:

```text
dist\WebForge\WebForge.exe
```

## Build the Inno Setup installer

Install Inno Setup 6 or 7 and run:

```text
build\build-installer.bat
```

Output:

```text
release\WebForge-Desktop-Setup-4.4.5.exe
```

The installer uses `%LOCALAPPDATA%\Programs\WebForge`, creates Start Menu and optional desktop shortcuts, launches WebForge after setup and includes a standard Windows uninstaller.

The builder also repairs the common case where npm reports success but Electron's binary download was skipped. It clears `ELECTRON_SKIP_BINARY_DOWNLOAD`, enables install scripts, runs Electron's official binary installer and retries with a clean cache before failing. The script then verifies `electron.exe`, `default_app.asar`, Chromium resource packs and ICU data before Inno Setup runs.

## Element rotation (4.4.5)

Selected elements now have a green rotation handle above the resize box. Drag it to rotate freely or hold **Shift** to snap to 15-degree increments. The Design inspector also provides a rotation slider, numeric angle, 90-degree actions and reset. Right-click any selected element for rotation actions, or use `[` and `]` to rotate by one degree (hold Shift for 15 degrees). Rotation uses the CSS `rotate` longhand so existing translate, scale and transform effects remain intact, and it supports responsive breakpoints plus website dark-mode overrides.

## PHP Template and Live PHP canvases (4.4.0)

PHP pages now have two explicit editor modes:

- **Template** displays editable HTML with protected PHP placeholders.
- **Live PHP** starts the local PHP server and shows the actual server-rendered page inside the WebForge canvas. Live output is read-only so dynamic output cannot accidentally overwrite the PHP template.

Whole-page AI edits, visual edits, undo, save and export now use the PHP-aware parser. PHP preambles such as `declare(strict_types=1)`, inline blocks, attribute expressions and postambles remain in their original executable positions.

## 4.4.0 final AI verification

WebForge 4.4 was tested as a complete AI website-building pipeline rather than only an HTML rewrite tool.

- **53/53** Node AI, asset, PHP, import, ZIP and project tests passed.
- **8/8** focused AI Site Architect browser checks passed.
- **116/116** complete editor regression checks passed.
- **28/28** generated streaming/social website checks passed.
- **205/205 combined automated checks passed.**

The generated-site checks covered multi-page output, responsive desktop/mobile rendering, website dark mode, local assets, attribution inventories, accessibility structure, SEO metadata, image loading, duplicate IDs, zero horizontal overflow and removal of reference-brand identity.

External internet access was unavailable in the build container. Openverse, Wikimedia Commons and provider-tool tests therefore used protocol-accurate local fixtures; the production application uses the public provider endpoints. No claim is made that every local LLM will match ChatGPT-quality judgement. WebForge improves consistency through strict structured planning, deterministic responsive rendering, optional two-pass refinement, audits and a built-in fallback planner.

See `tests\FINAL_AI_SYSTEM_REPORT.md` for the detailed report and evidence.

## Bundled PHP runtime

The Windows builder downloads the official PHP 8.5.8 x64 Non-Thread-Safe runtime, verifies its published SHA-256 hash, creates a WebForge preview `php.ini`, and places PHP under:

```text
runtime\php\php.exe
```

The finished WebForge installer also carries the Microsoft Visual C++ 2015-2022 x64 redistributable required by the official PHP build and installs it only when Windows reports that it is missing. Installed users do not need to install PHP separately or configure `PATH`. `WEBFORGE_PHP` remains available as an advanced override for testing a different PHP version.

## PHP preview diagnostics

**Run site** and the **Live PHP** canvas start PHP with development error display enabled, wait until the local server is actually accepting connections, and check the requested page before showing it. If PHP returns an error or no visible HTML, WebForge displays the HTTP status, requested page, PHP executable, project root, response body and PHP server output rather than an unexplained white window.

Limitations: WordPress, Laravel, database-backed sites, rewrite rules and other frameworks may require their normal local stack and configuration. WebForge's built-in preview is PHP's development server, not Apache, Nginx, MySQL or a production hosting environment. Dynamic markup generated entirely by PHP can be inspected in Live PHP and edited in source, but cannot always be mapped back to individual template elements.
