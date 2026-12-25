# PhishGuard — Client-Side URL Risk Auditor

PhishGuard is a zero-dependency, single-file (`index.html`) URL heuristic auditor built in HTML, CSS, and Vanilla JavaScript. It evaluates links locally in the browser using 12 deterministic rules and stores recent scans in `localStorage` without external APIs.

**Live Demo:** https://xazarsamadli.github.io/phishguard/

## Features
- **12 Heuristic Checks (0–100 capped score):** Missing HTTPS, raw IP hostname, punycode (`xn--`), suspicious TLDs, brand impersonation allowlist checks, deep subdomain chains, `@` obfuscation, URL length (>120), hyphenated/noisy domains, URL shorteners, credential wording, and non-standard ports.
- **Swiss-Cyber Telemetry UI:** Dark-themed layout, responsive scan history table with horizontal overflow handling, and a methodology modal.
- **Privacy-First:** No network requests or server-side logging; scan history stays in `localStorage`.
- **Quick Samples:** Includes one-click sample URLs covering low, medium, and high risk signals.

## Limitations
Static heuristic scoring is a screening aid, not a threat-intelligence feed, TLS validator, malware scanner, or ML classifier. Legitimate URLs can trigger false positives, and newly crafted phishing domains can evade rules.

## Run Locally / Deploy
Open `index.html` in any modern browser, or enable GitHub Pages from the `main` branch (`/(root)`).
