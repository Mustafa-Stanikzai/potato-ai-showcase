<p align="center">
  <img src="potato-logo-horizontal.svg" alt="Potato" width="260">
</p>

# Potato: AI phone host for restaurants

> **Status:** No longer live. Built from August to November 2026. The source code is private and available on request.

Potato answers a restaurant's phone with an AI voice agent, so no caller is left on hold. It takes pickup and delivery orders, books tables, answers questions about the menu and hours, and hands the call to a manager when needed. Every call shows up live on the manager's dashboard.

Built with [Claude Code](https://claude.com/claude-code), Anthropic's AI coding tool. Every change was reviewed and tested before it was deployed.

## Features

- **Answers several calls at once:** takes orders, books tables and answers menu, hours and location questions in a natural voice.
- **Knows when to hand off:** texts or transfers the call to the manager when a caller is upset, asks for a person or has a safety issue.
- **Live dashboard:** orders, reservations, full call transcripts and analytics (busiest hours, calls answered while closed, what callers asked for).
- **Fast setup:** finds the restaurant on Google Places and reads its menu from its website, PDFs or photos with the Claude API.
- **Reliable calls:** verifies Twilio requests, reconnects dropped lines, and rings the manager if the voice service fails.

## How it works

```mermaid
flowchart LR
  Caller((Caller)) -->|phone call| Twilio
  Twilio <-->|audio over WebSocket| Bridge[Call bridge<br/>Node.js]
  Bridge <-->|audio| Agent[ElevenLabs<br/>voice agent]
  Bridge -->|orders, bookings,<br/>transcripts| DB[(Supabase<br/>PostgreSQL)]
  DB -->|live updates| Dash[Manager dashboard<br/>Next.js]
```

1. Twilio receives the call and streams the audio to the call bridge.
2. The bridge connects the caller to the voice agent and runs the agent's tools: `create_order`, `book_table`, `alert_manager`, `transfer_to_manager`.
3. Orders, reservations and transcripts are saved in Supabase, and the dashboard updates in real time.

## Tech stack

| Area | Tools |
|---|---|
| Web app and dashboard | TypeScript, Next.js, React, Tailwind CSS |
| Voice | Twilio Voice, ElevenLabs voice agent |
| Call bridge | Node.js, WebSockets |
| Database and login | Supabase (PostgreSQL, Realtime, Auth) |
| AI | Claude API (menu reading) |
| Restaurant lookup | Google Places API |
| Hosting | Railway (two services: web app and call bridge) |
| Built with | Claude Code |

About 7,000 lines of TypeScript and SQL.

## Source code

The code is in a private repository and is available on request. Contact me at the email address on my resume or on LinkedIn.

## Author

**Mustafa Walid Stanikzai**, co-founder
