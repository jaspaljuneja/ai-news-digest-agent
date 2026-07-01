# Daily AI/Tech/Business News Digest — AI Agent

An autonomous AI agent that researches, curates, and delivers a personalized daily news briefing — built with Zapier's Agent framework, integrating live web search and Gmail.

## Problem

Staying current on AI, tech, and business news requires scanning multiple sources daily — a repetitive, low-value task better suited to automation. I wanted a system that could independently research, filter for quality, summarize, and deliver a digest without manual curation each morning.

## Solution

An AI agent configured to:
1. Search the web daily for high-signal stories across three categories (AI, Tech, Business)
2. Filter out low-quality, duplicate, or spam content
3. Synthesize each story into a headline + 2–3 sentence summary + source link
4. Format the result into a clean HTML email and deliver it via Gmail every morning at 8 AM

## Architecture

- **Platform:** Zapier Agents
- **Research layer:** Web Search + Visit Site tools (agent autonomously queries and reads source pages)
- **Delivery layer:** Gmail "Send Email" tool
- **Trigger:** Scheduled daily run (8 AM)
- **Output:** Structured HTML email with 5 curated stories

## Design & Debugging Process

Early versions of the agent shipped a static placeholder template instead of live content — the Gmail tool's `body` field had hardcoded HTML rather than a reference to the agent's generated output, so the email step was silently overriding the research step's results every run.

Root-caused by isolating each tool in the chain (research → synthesis → delivery) and testing with Agent Preview to confirm where dynamic output was breaking. Fixed by rewiring the Gmail body field to consume the agent's live-generated content rather than fixed text.

## Skills Demonstrated

- Requirements-to-workflow translation (defining "high quality" content filtering criteria for an autonomous agent)
- Agentic AI system design (tool orchestration across research, synthesis, and delivery layers)
- Debugging a black-box, non-deterministic system by isolating pipeline stages
- Product thinking: designing for a real personal use case, iterating based on output quality

## Screenshot

*(see /screenshots in this repo)*

## Future Improvements

- Add source diversity constraints (avoid over-indexing on one outlet)
- Add user feedback loop (thumbs up/down per story to refine future curation)
- Expand to Slack/SMS delivery channels
