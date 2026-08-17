# Mission Explainer

**Space, explained simply — for everyone on Earth.**

An AI-powered tool that turns real space missions and space agency programs into plain-language explanations, relatable analogies, and comprehension-check quizzes — with a deliberate focus on making space exploration relevant beyond the US and Europe.

Built for the **BeMyApp AI Builders Challenge — August 2026: Advance Space Exploration with AI**, using **IBM Bob** as the primary development tool.

🔗 **Live demo:** [add your CodePen/hosted link here]
🎥 **Demo video:** [add your video link here]

---

## Problem Statement

Space agencies around the world generate enormous amounts of valuable data and achieve remarkable milestones — but that information is usually published in technical, jargon-heavy language aimed at scientists and enthusiasts. This creates two gaps:

1. **A comprehension gap** — the general public struggles to understand what space missions actually do and why they matter, even though the underlying work often has direct, practical benefits (agriculture, disaster response, food security, climate monitoring).
2. **A representation gap** — public attention and educational material overwhelmingly center missions from NASA and ESA, while equally significant work from African space agencies — Kenya's KSA, South Africa's SANSA, Nigeria's NASRDA — rarely reaches the same audience, despite directly benefiting the communities discussing this challenge.

Mission Explainer addresses both: it makes complex space data understandable, and it deliberately includes missions that don't always make the headlines.

## Solution Description

Mission Explainer is a single-page web application where a user selects a space mission or program from a curated list — global missions (JWST, Artemis II, ISS, Voyager 1) alongside African missions and agencies (Taifa-1, SANSA, NASRDA) — and receives:

- **What's Happening** — a 2-3 sentence, jargon-free explanation
- **Think of it Like...** — a relatable, everyday analogy
- **Why It Matters** — a concrete real-world benefit tied to the mission
- **A 3-question quiz** — instant right/wrong feedback, to verify the explanation actually landed rather than just being read and forgotten

Users can also toggle **"Explain like I'm a..."** between Curious Kid, Curious Adult, and Space Nerd, which regenerates the explanation at a different depth and vocabulary level — the same underlying facts, reframed for different audiences.

### Why a quiz, not just an explanation?

Comprehension tools that only *display* information don't verify understanding. The quiz turns passive reading into active recall, which is a meaningfully different (and more effective) educational mechanism — and it's a concrete, testable signal that the AI-generated explanation was actually clear enough to answer questions about.

## AI Approach

The AI is not a bolt-on feature — it is the core functional component of the app. For every mission selected (and every audience-level change), the app sends a structured prompt to an LLM containing verified facts about that mission, and requests a structured JSON response with four parts: explanation, analogy, real-world benefit, and a 3-question quiz with marked correct answers. The app then parses and renders that JSON directly into the UI.

**Prompt design:** the AI is explicitly constrained to use *only* the facts provided in the prompt (not its own general knowledge), which reduces hallucination risk on specific claims like launch dates, agency names, and technical specifications.

**Provider flexibility:** the app supports OpenAI, OpenRouter (including free-tier models, used for development and testing), and any custom OpenAI-compatible endpoint — including **IBM Granite and watsonx**, which can be used as a drop-in replacement via the custom endpoint option, making the app easy to run entirely on IBM's stack.

**Error handling:** network failures, missing API keys, and malformed AI responses are all caught and surfaced as clear, user-facing messages rather than silent failures or raw console errors.

## Challenge Theme Alignment

Mission Explainer was built directly against the August Challenge theme of **Advance Space Exploration with AI**, specifically the objective of helping "transform space exploration from data-heavy to insight-driven systems" — the app takes exactly that data (mission facts, technical specifications) and converts it into insight (plain-language understanding, verified via quiz).

It maps to two of the challenge's listed solution areas:
- **Tools that translate complex space data into clear insights**
- **Space education and public engagement tools**

## How IBM Bob Was Used

IBM Bob was used as the primary development tool for this entire project:
- Initial build of the full single-page application (HTML/CSS/JS) from a detailed functional spec
- Iterative feature additions (the African-mission inclusion framing, the IBM Granite/watsonx compatibility messaging, a configurable OpenRouter model field)
- **Debugging:** Bob diagnosed and fixed two real issues during development — a `fetch()`/`file://` protocol error that was leaking to the console, and a quiz-answer bug where inline `onclick` handlers with embedded `JSON.stringify()` values broke on certain option text, silently preventing correct/wrong feedback from displaying. Both fixes were verified by re-testing the live app.

## Real-World Impact — and Its Honest Scope

Mission Explainer does not itself launch satellites, prevent floods, or grow crops. What it does is close the **communication gap** between the (very real) impact of missions like Taifa-1 — which supports drought and flood monitoring for food security across Kenya and East Africa — and the public's ability to understand and engage with that impact.

This matters concretely for:
- **Educators and science communicators** who need accurate, accessible explanations they can trust and reuse
- **Outreach teams at space agencies**, especially smaller/newer ones (like KSA, SANSA, NASRDA) that don't have the media budget or reach of NASA/ESA to tell their own story at scale
- **The general public**, particularly in regions where space programs are new, locally relevant, and under-communicated

The value here is not novel launch technology — it's making existing, high-impact work *visible and understandable* to people who would otherwise never encounter it in accessible form. That is a real, if intentionally scoped, form of impact.

## Feasibility

Mission Explainer is production-ready as a static, single-file web application:
- No backend, server, or database required
- No login or account system
- Runs entirely client-side; the only external dependency is the LLM API call
- Free to operate using OpenRouter's free-tier models
- Deployable instantly (single HTML file — works on GitHub Pages, Netlify, or any static host, or opened directly in a browser)

## Tech Stack

- HTML / CSS / vanilla JavaScript — no framework, no build step, no dependencies
- LLM integration via OpenAI-compatible chat completions API (OpenAI, OpenRouter, or custom endpoint including IBM Granite/watsonx)
- API key stored in browser `localStorage` only — never transmitted anywhere except directly to the chosen AI provider

## Missions Covered

| Mission / Program | Region |
|---|---|
| James Webb Space Telescope (NASA/ESA/CSA) | Global |
| Artemis II | Global |
| International Space Station (ISS) | Global |
| Voyager 1 | Global |
| Taifa-1 — Kenya's first Kenyan-built satellite | Africa |
| SANSA — South Africa's National Space Agency | Africa |
| NASRDA — Nigeria's space agency | Africa |

## Running Locally

1. Clone this repository
2. Open `index.html` in any modern browser
3. Click **⚙ Configure API Key**
4. Select a provider (OpenRouter recommended for free-tier access), paste your API key, and enter a currently-available model (check [openrouter.ai/models](https://openrouter.ai/models) filtered by "Free" — free model availability rotates)
5. Select any mission to generate its explanation

## Author

Built solo for the BeMyApp AI Builders Challenge, August 2026.
