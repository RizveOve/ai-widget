# Week 3: Embeddable AI Assistant Widget for SMEs

**Goal:** A white-label AI chat widget any SME site can embed with one script tag. Answers questions from the business's own content (menu, services, opening hours, FAQ). This is your "AI integration for small business" service made tangible — demo it in every sales meeting.
**Stack:** Widget in vanilla TS (framework-agnostic embed), backend on Next.js API routes / serverless, Claude API, RAG over client content.

## Daily Tasks

- **Day 1:** Scaffold monorepo: `widget/` (embeddable script) + `api/` (serverless backend). Basic chat UI that mounts via one `<script>` tag.
- **Day 2:** Backend: Claude API integration with system prompt template per client (business name, tone, language NO/EN). Streaming responses.
- **Day 3:** Content ingestion: crawl/upload client pages → chunk → embed → store (simple vector store or keyword retrieval to start). Answers grounded in client content only.
- **Day 4:** Widget UX: mobile-friendly, keyboard accessible, focus trap, ARIA roles, respects prefers-reduced-motion. Fallback "contact us" path when the AI can't answer.
- **Day 5:** Guardrails + GDPR: no personal data logging by default, EU-hosted processing note, rate limiting, prompt-injection resistance, refusal outside business scope.
- **Day 6:** Admin config: per-client JSON config (branding, welcome message, knowledge sources). Usage logging for billing.
- **Day 7:** Deploy demo instance loaded with Måm Asian Diner content ("What's vegan on the menu?"). Write sales one-pager in the README.

## Definition of Done
One-script-tag embed, working demo grounded in real client content, GDPR-conscious defaults.
