# VibeCheck — Cyber-Audit Control Tower

An AI-powered, purpose-aware website auditing platform built with Next.js, TypeScript, and Google Gemini. VibeCheck evaluates live URLs and raw source code across five weighted dimensions—**Security**, **Color Psychology**, **UI/UX**, **Backend/Performance**, and **Scalability**—generating actionable remediation fixes and real-world attack scenarios.


LIVE LINK ~ https://vibecheck-self-eight.vercel.app/

## Key Features

- **Red-Team Security Scanner (`securityChecker.ts`):** Detects leaked API keys and secrets (Google, Stripe, Supabase, Firebase, GitHub, AWS, JWTs), XSS injection sinks (`innerHTML`, `eval`, `dangerouslySetInnerHTML`, `document.write`), missing HTTP security headers (CSP, HSTS, `X-Frame-Options`), and insecure form actions.
- **Behavioral Color Psychology Engine (`psycheEngine.ts`):** Extracts dominant hex and Tailwind colors, maps HSL ranges to emotional responses, evaluates alignment against site purpose (`grocery`, `clinic`, `fintech`, `ecommerce`, `saas`), and recommends conversion-optimized palettes with estimated retention lift.
- **Performance & UI/UX Analyzer (`perfChecker.ts`):** Measures TTFB, payload size, DOM complexity, unoptimized images, render-blocking scripts, concurrent user breakpoints, and accessibility fundamentals (alt tags, viewport, heading hierarchy, font sizing).
- **AI Synthesis with Deterministic Fallback (`gemini.ts`):** Uses Gemini 2.5 Flash to synthesize top threats, behavioral verdicts, and executive summaries, with a built-in deterministic fallback engine that runs offline without an API key.
- **Interactive Control Tower & Presets (`presets.ts`, `PipelineModal.tsx`):** Includes three instant demo presets (*Vibe-Coded Grocery Store*, *Nervous Patient Clinic Booking*, and *High-Converting Secure SaaS*) plus a live AI Pipeline Inspector modal.
- **SSRF-Protected Live URL Auditing (`/api/audit`):** Blocks loopback, private, and link-local IP ranges (`localhost`, `127.x`, `10.x`, `172.16–31.x`, `192.168.x`, `169.254.x`) with a 5-second `AbortController` timeout.

## Scoring Breakdown

| Pillar | Weight | Focus Area |
| :--- | :---: | :--- |
| **Security** | 35% | Exposed credentials, XSS sinks, security headers, transport safety |
| **Color Psychology** | 25% | Emotional palette alignment with site purpose & target audience |
| **UI / UX** | 15% | Accessibility, mobile viewport, semantic headings, readability |
| **Backend / Perf** | 15% | TTFB latency, payload weight, render-blocking assets |
| **Scale** | 10% | Image optimization, DOM size, concurrent user capacity |

## Tech Stack

- **Framework:** Next.js 16 (App Router, Turbopack)
- **Language:** TypeScript & React 19
- **Styling:** Tailwind CSS v4
- **AI SDK:** `@google/genai` (Gemini 2.5 Flash)
- **Icons:** Lucide React

## Project Structure

```text
src/
├── app/
│   ├── api/audit/
│   │   └── route.ts          # SSRF-safe POST endpoint for URL & code audits
│   ├── globals.css           # Global styles
│   ├── layout.tsx            # Root layout & metadata
│   └── page.tsx              # Cyber-Audit Control Tower UI
├── components/
│   └── PipelineModal.tsx     # AI agent prompt & JSON schema inspector
├── lib/
│   ├── checkers/
│   │   ├── perfChecker.ts    # Performance, scale & UI/UX heuristics
│   │   ├── psycheEngine.ts   # Color-to-emotion & purpose alignment engine
│   │   └── securityChecker.ts# Secret leak, XSS & header scanner
│   ├── gemini.ts             # Gemini 2.5 Flash synthesis + offline fallback
│   └── presets.ts            # Built-in audit demo presets
└── types/
    └── audit.ts              # Core TypeScript interfaces
'''

