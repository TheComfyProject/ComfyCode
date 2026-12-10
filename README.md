<div align="center">

# </> ComfyCode

**English** · [日本語](README.ja.md)

**A code editor and live preview in a single HTML file.**

Write HTML, CSS, and JavaScript in a multi-file workspace, watch the
preview update as you type, then export everything as one portable
`.html` file. No account, no build step, no server.

[![Version](https://img.shields.io/badge/version-v1.3--public-blue)](https://github.com/TheComfyProject/ComfyCode/releases/tag/v1.3-public)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyCode/)

### [TRY IT ONLINE](https://thecomfyproject.github.io/ComfyCode/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/ComfyCode/releases/latest)

![ComfyCode](docs/screenshots/comfycode.png)

</div>

## Highlights

- **Single file**: the whole editor is one self-contained HTML file (about 224 KB) with zero external requests; it works fully offline
- **Multi-file workspace**: edit `.html`, `.css`, `.js`, `.json`, and `.svg` files side by side with tabs and a project explorer
- **Live preview with auto-bundling**: workspace CSS and JS are inlined into the HTML preview automatically, and **Export Single .html** produces one portable file you can share anywhere
- **Integrated console**: preview `console.log` output, errors, and warnings appear in the console drawer, and you can evaluate JavaScript in the preview context
- **Editor tools**: syntax highlighting, line numbers, find & replace, formatting and minifying, and one-click HTML snippets
- **Developer utilities**: a diff viewer, Base64 and URL encode/decode, and a color picker with HEX/RGB conversion
- **Layouts and viewports**: split horizontal/vertical, editor-only, or preview-only, with Desktop / 768px / 375px preview widths
- **Themes**: Comfy Dark, Monokai, and Comfy Light
- **Autosave**: your workspace is saved automatically in the browser's IndexedDB storage and restored on reload
- **Safe preview**: previewed code runs in a sandboxed iframe, so opening someone else's HTML cannot reach your saved workspace

## What is new in v1.3-public

- **IndexedDB storage:** the workspace now lives in IndexedDB instead of local storage, so it is no longer squeezed by the roughly 5 MB local storage limit. Existing local storage data is migrated automatically on first launch.
- **Honest save state:** if an IndexedDB write fails, the status bar shows the failure instead of claiming the workspace was saved.

## What was new in v1.2-public

- **Safety fixes:** file names can no longer inject markup, and a specific input string can no longer wipe the saved workspace.
- **Honest save state:** storage failures are reported as failures instead of being shown as successful saves.
- **Editor fixes:** the mobile toolbar no longer overflows, Japanese IME input is protected from accidental shortcuts, and the bundler and formatter no longer damage supported code.

## Getting Started

### Option 1: Use it online

Open the [live demo](https://thecomfyproject.github.io/ComfyCode/) and start writing. Add `style.css` and `app.js` files, reference them from your HTML as usual, and the preview bundles them for you.

### Option 2: Download and run locally

Download `ComfyCode.html` from the [latest release](https://github.com/TheComfyProject/ComfyCode/releases/latest) and open it in a modern browser. Everything, including the preview, works offline.

### Exporting your app

Click **Export Single .html** to download your project as one self-contained HTML file with all CSS and JS inlined: the same "one file, anywhere" format ComfyCode itself ships in.

## How It Works and Privacy

ComfyCode runs entirely in your browser. There is no server and nothing is uploaded: your files are stored only in your browser's IndexedDB storage on your device. The live preview runs in a sandboxed iframe without same-origin access, so previewed code cannot read or modify your saved workspace.

## Updates

On startup, the app checks `version.json` in this repository. If a newer version is available, a notice appears with a link to the release. When offline or the check fails, it shows that updates could not be checked. The app itself keeps working either way. Only the version file is fetched: no user data is sent.

## Known Limitations

- The workspace is stored in IndexedDB, whose quota depends on the browser and available disk space; export your work to keep it safe
- File import is capped at 20 files, 2 MB per file, 4 MB total
- There is no npm, package installation, or module bundling: JavaScript files are inlined as classic scripts, so `import`/`export` between workspace files is not supported
- Because the preview is sandboxed, previewed code cannot use same-origin APIs such as `localStorage` inside the preview
- No collaboration, accounts, or cloud sync; clearing browser site data deletes the saved workspace

## License

MIT: see [LICENSE](LICENSE).
