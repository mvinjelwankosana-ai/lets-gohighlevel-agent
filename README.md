# Let's GoHighLevel Agent

**An agent that builds a complete GoHighLevel system for a small business, block by block, and leaves every switch off until you say go.**

**Who it's for:** GoHighLevel consultants, agencies and freelancers who set up sub-accounts for service businesses (trades, solar installers, clinics, coaches) and want an AI to do the build while they stay in charge of anything that goes live or costs money.

Let's GoHighLevel Agent takes a short intake, reads what is already in the sub-account, and builds the whole client system in a fixed order: the foundation, then funnels and forms, then follow-up automations, then the AI chat agent, AI caller and missed-call text-back, then a test run with a test contact. It finishes with a short report of what was built and what is waiting on you.

Part of the **Lusana** family of agents, each named for the job it does. This one sets up GoHighLevel.

## Why

A GoHighLevel build has a dozen moving parts, and most of them depend on the ones before. Skip the custom fields and the form can't tag a lead; skip the team member on the calendar and it shows no times. Doing it by hand takes days and is easy to get half right.

- **One map, one order.** Twelve blocks in three groups, always built foundation first.
- **Build around what exists.** The agent reads the account before it writes, and never deletes or overwrites your work without a yes.
- **Nothing goes live by itself.** Workflows stay Draft, Conversation AI stays Suggestive, Voice AI stays off.
- **No spending.** Phone numbers, A2P registration and upgrades are yours; the agent names the one step.
- **Proof at the end.** A test contact runs the whole path, and the report lists what fired and what didn't.

## The map

| Group | Blocks |
|---|---|
| Client acquisition | 1 VSL funnel · 2 Pre-call page · 3 Lead capture form · 4 Email outreach · 5 Google reviews |
| Service delivery | 6 Sales pipeline · 7 Lead follow-up automations · 8 Booking calendars · 9 Sales funnel |
| AI agents | 10 AI chat agent · 11 AI caller · 12 Missed-call text-back |

A walk-through of the same map with screenshots: [How I build with GoHighLevel](https://mvinjelwankosana-ai.github.io/mvinjelwankosana-ai/lets-gohighlevel/).

## How it works

```mermaid
flowchart LR
    I[Intake<br/>business, booking, brand] --> R[Read the sub-account]
    R --> F[Foundation<br/>fields, tags, stages, calendar]
    F --> P[Funnels and form<br/>in the browser]
    P --> W[Automations<br/>created as Draft]
    W --> A[AI chat, AI caller,<br/>missed-call text-back]
    A --> T[Test contact<br/>runs the whole path]
    T --> REP[Report by block<br/>+ build sheet]
    REP --> Y{Your yes}
    Y --> L[Publish workflows,<br/>switch on AI]
```

| Part | File | What it does |
|---|---|---|
| Playbook | `PLAYBOOK.md` | The rules and steps the agent follows, block by block |
| Claude Code agent | `.claude/agents/lets-gohighlevel-agent.md` | Lets Claude Code hand a GoHighLevel build to this agent |
| Claude skill | `skill/SKILL.md` | The same playbook as an Agent Skill for Claude apps |
| Example | `examples/intake.example.md` | A filled-in intake for a fictional solar installer |

## Use it

**With Claude Code:** copy `.claude/agents/lets-gohighlevel-agent.md` and `PLAYBOOK.md` into your project, connect the GoHighLevel MCP server, and ask Claude to build the sub-account.

**With the Claude apps:** zip the `skill/` folder and add it as a skill, connect GoHighLevel, then say "Build the GoHighLevel system for <sub-account>".

**With another AI:** paste `PLAYBOOK.md` into its instructions and give it access to the GoHighLevel API. Funnels, forms and Conversation AI need a browser the AI can use, because the API can't build them.

## Rules the agent follows

- Never build in a sub-account you didn't name.
- Never guess an id; read every write back.
- Workflows stay Draft, Conversation AI stays Suggestive and Voice AI stays off until you say go.
- No messages to real leads during the build.
- Never buy, upgrade or register anything, and never type a password.
- Client contact details are never copied into notes.

## Notes

- GoHighLevel's API and connector change often. The playbook names what each block needs, not exact endpoint names, so it keeps working as they change.
- Built by Nkosana Mvinjelwa ([Studio44 Cape Town](https://linktr.ee/mvinjelwankosana)), with Claude as a pair programmer. It started as the agent I use to set up AI receptionists for solar and electrical installers; the example here is fictional.
- More agents from the same family, such as [Lusana Ask](https://github.com/mvinjelwankosana-ai/lusana-ask) for intake sheets and [Lusana Chase](https://github.com/mvinjelwankosana-ai/lusana-chase) for outreach follow-ups, are on my profile: [github.com/mvinjelwankosana-ai](https://github.com/mvinjelwankosana-ai). Follow along if they're useful to you.

## License

MIT
