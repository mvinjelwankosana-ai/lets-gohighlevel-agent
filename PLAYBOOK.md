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

The 12 blocks come together as seven AI employees. Each one has a single job that no other employee does, runs on the blocks listed beside it, and is switched on in this order, so the client gets value from the first week while the rest is built.

1. **AI Receptionist** (the first one every client gets): answers every new enquiry within minutes, by SMS, web chat or email, and texts back every missed call with the booking link. It asks the qualifying questions and books qualified leads into the calendar. Blocks 3, 6, 8, 10 and 12.
2. **Follow-up Employee:** keeps every open lead moving until there is a decision. That covers leads who haven't booked yet and leads waiting on a quote, then it closes them as won or lost so nobody is chased forever. Blocks 4, 6, 7 and 9.
3. **Appointment Employee:** looks after every booked appointment: the confirmation, reminders 24 hours and 1 hour before, and a new time for anyone who doesn't show. Blocks 7 and 8.
4. **Review Employee:** gets Google reviews by reaching out to the client's previous customers, starting with their existing customer list, and to every new customer once the job is done. Block 5.
5. **AI Caller:** the voice of the business. It answers and makes phone calls, books into the calendar and hands over to a person when needed. Block 11. Stays off until the consultant says go.
6. **Reactivation Employee:** goes back to old enquiries that never booked, months later, with a reason to talk again. Block 4 (email outreach) with its own workflow.
7. **Reporting Employee:** sends the business owner a short weekly summary: new enquiries, bookings, no-shows, jobs won and new reviews, from the pipeline and calendar data.

Each job belongs to one employee only: the Receptionist handles first contact, the Follow-up Employee handles open leads, the Appointment Employee handles booked ones, and the Review and Reactivation Employees handle past customers and old enquiries.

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
