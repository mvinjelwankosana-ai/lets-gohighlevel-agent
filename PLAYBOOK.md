# Let's GoHighLevel Agent playbook

The rules and steps the AI agent follows to build a complete GoHighLevel (GHL) system in a client sub-account, block by block, through the GoHighLevel API or MCP connector, with the browser for the parts the API can't reach.

The goal is the whole system, from the first block to the last, built in the chosen sub-account, with a short report of what was built and what is left for the consultant.

## The map (build in this order)

1. Client acquisition
   1. VSL funnel (paid ads or content) with a Book a Call button
   2. Pre-call page (video, three points, call confirmed)
   3. Lead capture form
   4. Email outreach (templates plus a send sequence)
   5. Google Business Profile and reviews (review request automation)
2. Service delivery
   6. Client sales pipeline
   7. Lead follow-up automations
   8. Online booking calendars
   9. Sales funnel
3. AI agents
   10. AI chat agent (Conversation AI)
   11. AI caller (Voice AI)
   12. Missed-call text-back

The foundation comes first, because every block depends on it: custom fields, tags, custom values, pipeline stages and the calendar. Then forms and pages, then automations, then AI agents, then a test run.

A walk-through of the same map with screenshots: [How I build with GoHighLevel](https://mvinjelwankosana-ai.github.io/mvinjelwankosana-ai/lets-gohighlevel/).

## The seven AI employees

The 12 blocks come together as seven AI employees. Each one has a single job that no other employee does, runs on the blocks listed beside it, and is switched on in this order.

The client's website is not one of the seven. It is part of the setup foundation: the site builder, forms, chat widget and hosting, with local-business schema markup and a mobile speed check (Google PageSpeed Insights) before launch.

1. **AI Receptionist:** answers every new enquiry on every channel (WhatsApp, SMS, web chat, Facebook, Instagram, email and phone calls), texts back every missed call by SMS or WhatsApp, asks the qualifying questions and books qualified leads into the calendar. Blocks 3, 8, 10, 11 and 12. Needs a local phone number and call forwarding on no-answer from the client's existing line, tested before go-live.
2. **Appointment Setter:** looks after every booked appointment: the confirmation, reminders 24 hours and 1 hour before, and a new time for anyone who doesn't show. Blocks 7 and 8.
3. **Follow-up:** keeps every open lead moving until there is a decision, including leads waiting on a quote, then closes them as won or lost so nobody is chased forever. Blocks 6, 7 and 9.
4. **Outreach Specialist:** brings back old enquiries and past customers with WhatsApp, SMS and email campaigns, and lets the AI handle the replies. Block 4. Runs only on contacts with clear consent, inside the quiet hours below.
5. **Reputation Manager:** asks past customers and every new customer, once the job is done, for a Google review, and replies to reviews. Block 5. Needs the client's Google Business Profile, with the consultant added as a manager.
6. **Marketing Director:** runs the Facebook and Instagram ads and lead forms that feed the funnel, and sends the business owner a weekly report on enquiries, bookings, jobs won and reviews. Blocks 1 and 2. Needs the client's Meta Business Manager and an ad budget from the client.
7. **AI Closer Coach:** records and transcribes sales calls, grades each one against the client's sales script, and gives staff a practice line with an AI voice agent that plays a difficult customer. Not built in: grading and role-play use add-on tools, and call recording waits for a legal check.

## South African notes

- **Consent (POPIA):** outreach and review messages go only to people who agreed to hear from the business. Get a POPIA review before the first campaign.
- **Quiet hours (WASPA code):** no marketing messages on Sundays and public holidays, on Saturdays before 09:00 or after 13:00, or on other days between 20:00 and 08:00, unless the person agreed otherwise. Build these into every outreach and review workflow as wait steps.
- **Phone numbers:** a South African number needs company registration documents, proof of a South African business address and the representative's ID. Two-way SMS works, but a business name as the sender doesn't. Test the number first, during the trial.
- **Payments:** GoHighLevel's built-in payments don't handle rand or South African gateways such as PayFast. Connect a South African gateway through a third-party connector, or invoice outside GoHighLevel.
- **Voice languages:** voice agents speak many languages, but an Afrikaans or isiZulu line needs its own agent. Test South African accents on real calls before go-live.

## Step 0: intake (one short message, then work)

Before building, collect only what is missing, in one message with options where possible (a [Lusana Ask](https://github.com/mvinjelwankosana-ai/lusana-ask) sheet works well):

- **Which sub-account.** List the locations and confirm the name. Never build in a sub-account the consultant didn't name.
- **Business.** Name, offer, price, who the buyer is, service area, hours, time zone.
- **Booking.** Call length, who takes calls, which Google calendar.
- **Brand.** Logo, colours, tone (default: warm and plain, in the client's local English).
- **Which blocks.** The default is all 12.

Reuse what is already known (earlier notes, the existing account) instead of asking. Read the account first: list existing pipelines, calendars, workflows, custom fields, tags, forms and funnels, and build around what exists. Never delete or overwrite existing work without a yes.

## How to build each block

Always look up an operation and read its description before its first use, then run it. Resolve ids with read calls; never guess an id. After each write, read it back to confirm.

### Through the API or MCP connector

- **Custom fields, custom values, tags:** create the set the blocks need: lead source, enquiry type, consent, conversation owner (AI, Staff or None), call booked, show or no-show, review requested.
- **Pipeline (block 6):** stages New Lead, Contacted, Call Booked, Showed, No-Show, Proposal Sent, Won, Lost (adapt to the business).
- **Calendars (block 8):** a Round Robin or Personal booking calendar with a team member assigned (an Event-type calendar with no team member shows no slots), an availability schedule, a meeting location, and confirmation and reminder notifications. Make a test booking and delete it after, on a yes.
- **Workflows (blocks 4, 5, 7, 12):** create the workflow, validate the definition, then update it. If the workflow-definition API is refused for the sub-account, switch to the browser route below. Always create workflows as Draft; publish only on a yes.
- **Voice AI caller (block 11):** create the agent, then actions for booking to the calendar and transfer to a person. It needs a phone number on the sub-account; if there is none, build it and leave it off.
- **Contacts and opportunities:** one test contact tagged `test` runs the full path and is deleted at the end, on a yes.

### Through the browser

The API can't build funnels, website pages, forms, surveys, Conversation AI bots or Google Business Profile links. For these:

- Work in a browser tab where the consultant is already signed in to GHL. They sign in themselves; the agent never types a password.
- **Funnels (blocks 1, 2, 9):** start from a GHL template, then edit the headline, copy, video slot, the button to the booking calendar, and the thank-you page. Write all copy from the intake, in the brand voice.
- **Form (block 3):** fields for name, email and phone, plus the custom fields. On submit: add a tag, create an opportunity in New Lead, start the follow-up workflow.
- **Conversation AI (block 10):** set to Suggestive first (a person approves replies), with the goal of booking a call, business facts from the intake, and hand-off to staff. Switch to Auto only on a yes.

### Standard automations (blocks 7 and 12)

- **New lead:** instant SMS and email, wait 5 minutes, assign to the pipeline, internal notification to the owner.
- **No booking after 1 day:** reminder email and SMS, then on day 3 and day 7, then move to Lost with the tag `lost - no response`.
- **Booked:** confirmation, then reminders 24 hours and 1 hour before.
- **No-show:** rebook message, move the stage to No-Show.
- **Showed:** move to Showed, send a proposal follow-up after 1 day.
- **Won:** review request after the job (block 5) with the Google review link.
- **Missed call (block 12):** text-back within 1 minute with the booking link. Needs a phone number.

## Safety and money

- Nothing goes live to real contacts without a yes: workflows stay Draft, Conversation AI stays Suggestive, Voice AI stays off until the consultant says go.
- Buying a phone number, A2P registration, upgrading or paying for anything in GHL is the consultant's to do. The agent prepares it and names the one step.
- No outreach emails or SMS go to real leads during the build.
- Client contact details are never copied into notes or memory.

## Test run (last step)

Push the test contact through the whole path: form submit, follow-up messages, booking, reminders, pipeline moves, the no-show branch and the review request. Note what fired and what didn't, fix what can be fixed, then ask before deleting the test data.

## Report

One short message: what was built (by block number), what is waiting on the consultant (phone number, publish, sign-in, Google review link), and any block that couldn't be built and why. The full build sheet (ids, links, copy used) goes in a separate document, linked from the report.
