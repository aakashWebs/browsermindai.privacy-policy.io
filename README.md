# BrowserMind AI

Chrome Manifest V3 extension for analyzing, summarizing, explaining, rewriting, translating, and asking questions about the active browser tab.

## Features

- **On-Device Default (Chrome Built-in AI):** Uses `LanguageModel`, `Summarizer`, `LanguageDetector`, `Rewriter`, and `Translator` locally on supported Desktop Chrome 138+ devices with zero external network calls.
- **Optional Bring Your Own Key (BYOK):** Connect OpenAI, Anthropic Claude, Google Gemini, or a custom OpenAI-compatible `https://` endpoint in Settings. Includes a transmission notice and 1-click **Clear API key** button.
- **Context-Adaptive Quick Actions:** Automatically prioritizes **Explain Code** on developer pages and **Summarize** on articles, plus **Rewrite**, **Translate** (English, Hinglish, Spanish, French, German, Japanese, Chinese), and streaming Q&A.
- **Floating Selection Button:** Shows a quick-launch button near highlighted text (`>= 3` characters) on `http://` and `https://` pages.
- **Popup Controls:** Compact (`400px`) / expanded (`720px`) width toggle and session-scoped custom response guidelines.

## Privacy & Storage

- **Active Tab Access (`activeTab` + `scripting`):** Reads page text, code snippets, and selection only when you open the popup and run an action.
- **Ephemeral Session (`chrome.storage.session`):** Stores active-tab conversation turns, prompt draft, and custom guidelines in memory; cleared on tab switch, URL navigation (excluding `#hash`), tab close, browser startup, or **Clear**.
- **Local Preferences (`chrome.storage.local`):** Stores optional BYOK provider settings/API key and popup width preference locally on your device.
- **No Backend or Tracking:** No developer server, telemetry, analytics, cookies, `localStorage`, `sessionStorage`, or `IndexedDB`.
- **Privacy Policy:** See [docs/privacy.html](docs/privacy.html) (standalone page ready for HTTPS hosting, e.g. GitHub Pages).

## Development & Verification

```bash
npm install
npm run build:ext   # Next.js static export -> MV3 package in dist/
npm run verify:ext  # Validate dist/manifest.json, CSP, and banned APIs
npm run typecheck   # TypeScript type-check (tsc --noEmit)
npm test            # Vitest unit tests
npm run test:e2e    # Playwright unpacked MV3 tests
```

## Load Unpacked in Chrome

1. Run `npm run build:ext`.
2. Open `chrome://extensions` and enable **Developer mode**.
3. Click **Load unpacked** and select the `dist/` directory.

## Chrome Web Store Packaging

- Production archive: `browsermind-ai-v0.1.0.zip` (`manifest.json` at archive root, built from `dist/`).
- Pre-publication audit and checklist: [CHROME_STORE_READINESS.md](CHROME_STORE_READINESS.md).
- Standalone Privacy Policy page: [docs/privacy.html](docs/privacy.html) (update `support@example.com` and host over `https://` before submitting).
