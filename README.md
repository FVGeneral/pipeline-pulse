# Testing 101 — GitHub

A pipeline verification harness branded for ViewPoint Partners. This tool validates that the full GitHub → CI → build → deploy → runtime pipeline is wired up correctly.

## What it tests

- Static asset serving end-to-end
- Google Fonts and CSS load through the pipeline
- JavaScript execution (canvas animation, async flows, event handlers)
- DOM mutations and modal layering
- Animation, scrolling, and interactivity on target environments

## Modes

- **Run Full Check** — Sequential probe of all 8 mock services
- **Quick Ping** — Fast check of the 3 core services
- **Chaos Mode** — Intentionally fails ~45% of checks to verify error-state rendering

## Brand

Built using the ViewPoint Partners brand system: royal blue (#0072da), orange accent (#ed8c00), warm gray (#63666f), and warm black (#202621). Inter is used as a Proxima Nova substitute for web rendering.

## Deploy

Open `index.html` in any modern browser. No build step, no dependencies.

---

Internal pipeline verification tool — not for production monitoring.
