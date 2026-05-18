# Pipeline::Pulse

A fake testing tool for verifying deployment pipeline connections end-to-end.

**This is not a real monitoring tool.** It's a single-file HTML artifact designed to be pushed through your full dev/CI/CD pipeline to confirm that:

- Static asset serving works
- CSS and web fonts load correctly
- JavaScript executes (canvas animation, async flows, event handlers)
- DOM mutations render properly
- Modal/overlay layering behaves

## Features

- 8 mock services with simulated latency and probing
- Live animated oscilloscope signal trace
- Scrolling timestamped diagnostic log
- Three test modes:
  - **Run Full Pulse** — sequential probe of all services
  - **Quick Ping** — fast check of the first three
  - **Chaos Mode** — intentionally fails ~45% of checks so you can verify error-state rendering
- Latency, uptime, and packet counters
- Hidden easter egg: type `PING` anywhere

## Usage

Open `index.html` in any modern browser. No build step, no dependencies.

## Deploy

Drop the file anywhere that serves static HTML — S3, Netlify, Vercel, GitHub Pages, an Nginx box, whatever you're testing.

---

Built as a pipeline verification artifact. Once the real tool ships, this can be retired.
