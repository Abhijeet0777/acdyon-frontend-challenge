# DECISIONS.md

## 1. Why this Ingestion Strategy over the Obvious Alternative?

The landing page features a simulated scraper console running **Acdyon Sandboxes**. The strategy centers around running headless browser instances inside isolated, ephemeral **Firecracker micro-VMs** with **Playwright-Stealth** and **automatic proxy/fingerprint rotation**.

*   **Rejected Alternative:** Running simple `axios` + `cheerio` node scripts with a hardcoded list of proxies.
*   **Why Rejected:** Sites like Indeed and LinkedIn utilize advanced anti-bot systems (Cloudflare, Akamai). They perform **TLS fingerprinting (JA3/JA4)** and **HTTP/2 settings validation**. A node-fetch client is flagged instantly. Furthermore, static IP list rotation is easily blacklisted. 
*   **The Chosen Path:** Ephemeral Firecracker micro-VMs ensure that each scraper batch starts with a 100% fresh browser state, free of lingering local storage or cookie tracking. Playwright-Stealth overrides navigator variables (`navigator.webdriver`, `chrome.runtime`, WebGL contexts) to emulate organic users. Additionally, targeting the target's standardized **JSON-LD schema markup** rather than brittle CSS DOM selectors ensures the parser doesn't break when CSS class hashes change.

---

## 2. Trade-offs Made & Plan for a Real Week

*   **Time Limit Trade-off:**
    To ship a high-fidelity home page under the time limit, I chose a **static HTML/CSS/JS architecture** using the Tailwind CSS Play CDN. I also built a fully simulated browser terminal sandbox rather than deploying a live API/sandbox server. This eliminated build compilation times and avoided deployment issues, allowing me to focus 100% of my time on UI polish, micro-interactions, and responsive design.
*   **What I'd do with a Real Week:**
    1.  **Backend Integration:** Build a real Node.js/TypeScript backend API that actually provisions local Docker/Firecracker instances on-demand, running real scrapers against sandbox sites. Stream live execution logs to the frontend via WebSockets.
    2.  **Modern Framework:** Rebuild using Next.js (App Router) + Tailwind + Framer Motion. This would allow server-side rendering (SSR) for SEO optimization, static site generation (SSG) for docs/features, and type-safety.
    3.  **Visual Regression & End-to-End Tests:** Implement Playwright visual comparison tests to verify layout rendering across 390px, 768px, 1024px, and 1440px breakpoints automatically on push.

---

## 3. Development Assistance & Personal Verification

*   **Where templates and boilerplate generators were used:**
    *   Drafting the skeletal SVG layouts and responsive grid setups in CSS.
    *   Scaffolding the initial sequence tracker array structure for the Konami code keys.
    *   Drafting the basic command-to-output mapping structure for the terminal commands dictionary.
*   **What was personally verified & changed:**
    *   **Mobile Keyboard Input (Critical Bug Fix):** The initial keydown sequence listener template does not support virtual mobile keyboards properly (as they dispatch different key events on iOS/Android). I refactored the logic to focus an invisible `<input>` field, capturing input events directly and binding them to the screen buffer. This ensures the demo is 100% usable on mobile layouts (390px).
    *   **Log Render Queue:** Refactored the initial nested setTimeout delays to use a clean, promise-based async/await delay queue to guarantee sequential message printing.
    *   **Dark Mode Contrast Audits:** Verified that text-contrast ratios meet WCAG AA standards in both modes, manually correcting the grey and indigo background classes to guarantee readability.
