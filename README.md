# CloseBot GoHighLevel Integration: How the OAuth Setup Works, What Each Plan Costs, and When Native Conversation AI Is Enough (Step-by-Step Connect Guide + Plan Table)

Connecting CloseBot to a GoHighLevel sub-account takes about fifteen minutes: add the sub-account as a Source, approve the OAuth prompt, tick one checkbox that most walkthroughs skip, and the connection is live. The hours go into the job flow and the knowledge library, not the connection. Below is the exact connect sequence, the current plan lineup with prices, and a straight answer on when GoHighLevel's own Conversation AI is the cheaper call.

> **Short version.** Test on Free (100 messages a month, one seat, unlimited agents and sources). Move to Business at **$97/month**, or **$970/year**, when a client's flow is actually booking appointments. Agencies reselling AI under their own brand need Agency at **$397/month** for the white-label client portal and per-message re-billing. 👉 [Start free and connect your first sub-account](https://app.closebot.com/a?fpr=li87)

## CloseBot plans and what each one includes

| Plan | Price | Messages and seats | Who it fits | Get started |
| --- | --- | --- | --- | --- |
| Free | $0 | 100 messages/month, 1 seat, unlimited agents and sources | Testing one sub-account before you spend anything | [Start free](https://app.closebot.com/a?fpr=li87) |
| Business | $97/mo, or $970/year (about $81/mo) | Up to 100,000 AI replies/month, unlimited seats, no per-message fee | One agency running client flows on its own account | [Start the Business plan](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| Agency | $397/mo | White-label client portal, re-billing at $0.012 per message | Agencies selling AI as a line item to clients | [See the Agency plan](https://closebot.com/plans?fpr=li87) |
| Growth | Custom | HIPAA, quarterly audits, priority uptime and support | Regulated or high-volume client accounts | [Ask about Growth pricing](https://closebot.com/plans?fpr=li87) |

Two caveats worth knowing before you budget. CloseBot's own pages have disagreed on the entry price, and the $397 Agency figure is the last number it stated publicly rather than a freshly republished one, so confirm the current amount on the checkout screen. Also: **paid plans come with a 7-day trial, and CloseBot states plainly that it does not issue refunds.** The free plan and the trial are the entire evaluation window, which is why the free tier matters more here than on a product with a 30-day money-back guarantee.

The Free tier is a real test environment rather than a demo: one seat, 100 messages a month, unlimited agents, and unlimited sources, so you can point a single agent at several client sub-accounts before upgrading. What it will not do is carry client volume. Reported caps on that tier include a five-action limit per job flow, 1MB of knowledge storage, and access to two of the five supported AI providers.

## What CloseBot actually adds to a GoHighLevel sub-account

CloseBot is a separate platform with its own billing that attaches to GoHighLevel through OAuth. GoHighLevel stays the CRM: contacts, calendars, pipelines, workflows, and the messaging channels themselves. CloseBot reads eligible conversations flowing through those channels and replies through them, then writes the result back as tags, custom field values, and appointments.

Everything you build sits on three objects:

- **Source** is where the conversation comes from, in this case a HighLevel sub-account.
- **Persona** controls tone, identity, and how replies are split into messages.
- **Job Flow** is the drag-and-drop logic the agent follows, with branches, objectives, and tool permissions per node.

A qualified lead moves through it like this: new lead → HighLevel conversation → CloseBot agent → qualification questions → update HighLevel with tags, fields, and a booked appointment → trigger the sales process. The AI does not become the business system, which is the point. It handles one job inside a journey that GoHighLevel already runs.

## Connecting GoHighLevel as a Source

This is the current sequence as documented by CloseBot. The screens are simple; the details are where people get stuck.

1. In CloseBot, open **Agents ▸ Sources** and click **New Source**. You get a tile for each supported integration.
2. Choose **HighLevel LeadConnector** (older docs call it "HighLevel Sub-Account"; it's the same connection) and click **Next → Connect**.
3. A pop-up opens with HighLevel's OAuth screen. Pick the workspace or sub-account you want to authorize. If you aren't logged in, you'll be asked to sign in first.
4. Back in CloseBot, tick **"Allow CloseBot to create/update fields."**
5. Click **Add Source**. Landing on the Sources list means it worked.

Step 4 is the one to slow down on. Without that checkbox, your agent can hold a conversation but can't write the answers into your custom fields, so qualification data stays in the transcript instead of the contact record. Front-page tutorials that predate the current UI often skip it entirely.

If OAuth fails, the fix is not to keep clicking Connect. Log out of the CRM, clear cookies, log back in, then retry.

One agent can listen to multiple Sources, and CloseBot will add any missing fields when you attach several sources to the same AI workflow, because every source in a workflow has to share the same field set. That matters for agencies standardizing a flow across clients: build the field list once, and the second sub-account gets wired up in a couple of minutes.

## Set the filters before you build the flow

A connected sub-account does not mean every conversation gets an AI reply. CloseBot's Source Filters decide which conversations the agent touches, currently by channel and by tag.

Leaving filters wide open produces the failures agencies get called about: an old lead from last year's campaign gets a cheerful follow-up, two agents answer the same thread, or a salesperson and the AI reply over each other. Define an explicit "AI on" condition and an explicit "AI off" condition instead of relying on defaults.

The practical version is a tag. Put `AI Off` on any contact a human has taken over, and the contact stops entering AI job flows for as long as the tag is present. The workflow becomes: salesperson takes over → tag applied → AI goes quiet → human conversation, no double replies. Route the obvious handoff cases to a person from the start: someone asking for a human, a complaint, price negotiation, anything sensitive, or a question the knowledge library can't answer reliably.

## Persona, job flow, knowledge library: what a real build looks like

CloseBot's own worked example is a co-working space concierge named Sam, built for Think Tank Cowork, and it's a useful template because the requirements are messy in the way real front-desk work is messy.

**The persona.** Sam's "How to Respond" instructions are a list of constraints rather than a personality sketch: never use the person's name, don't be exclamatory or over-the-top, only answer questions you actually know the answer to, stay on the topic of the co-working space, and escalate in stages. Frustration gets the support contact and a promise of a fast reply; continued frustration gets the support phone number; if it keeps going, the owner's email. Copy that escalation ladder for any client whose front desk currently absorbs complaints.

**The job flow.** Go to **Agents ▸ + New Workflow**, choose **GoHighLevel** as the workflow type, attach the source and enable it only for **Live Chat** and **SMS**, then **Create From Scratch** and connect the persona. The branches in Sam's flow: is this an existing member or a new one? Existing member, answer their questions. New member, collect first name and email if the CRM doesn't already have them. Wants a tour, send the booking link (or book conversationally instead). Wants a day pass, send the purchase link.

Two build habits from the same guide save real time. Keep each objective's **Short Description** short and literal so the model knows exactly what to do, and turn on **Allow Skip** for any field you're collecting, so a returning contact isn't asked for information GoHighLevel already holds.

**The knowledge library.** Under **Knowledge Library › + Add Files**, add a **Web Crawl** of the client's site. Breadth 10 links and Depth 2 levels covers most small-business sites. Put dynamic facts in **Notes** rather than in a document: Wi-Fi passwords, printer codes, the day-pass door code. Notes are editable in place, so a changed Wi-Fi password is a one-line edit instead of a delete-and-re-upload. Connect every item to the HighLevel source, then publish and test in the Test pane before a live lead ever sees it.

If you want the shortcut version of this whole build, the plans page is the place to start a trial and work through it on one sub-account: 👉 [Open a CloseBot trial and build the first flow](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87)

## Let tags carry the handoff back to GoHighLevel

CloseBot can add and remove HighLevel tags, and tags start workflows. That single capability is the cleanest bridge between the AI conversation and the rest of your automation, and it's the part most tutorials leave out.

A working pattern: the agent decides a lead is qualified, applies `Qualified-AI`, and stops there. A GoHighLevel workflow picks up the tag, creates the opportunity, moves the pipeline stage, notifies the salesperson, and sends the internal brief. CloseBot books the appointment and applies `Consultation Booked`; confirmation and reminder sequences stay in GoHighLevel, where they already work and where the client can edit them without touching the AI.

Node-level tool permissions make this safer. Each Agent Node carries its own instructions, allowed tools, and exit conditions, so you can withhold booking tools until a lead is actually qualified. A sensible split: the unqualified node gets Read FAQ, Update Contact, and Modify Tag; the qualified node adds Check Availability, Book Appointment, Reschedule, and Update Contact. An unqualified lead never reaches the tools that assume a sales-ready conversation. Paid plans extend this with custom tools that call external APIs.

## What the booking actually does

Conversational booking means the customer never leaves the chat to open a scheduling page. The agent queries the connected calendar for real availability instead of reading times written into a prompt, uses the contact's time zone when the source carries one, and can route to different calendars depending on what the customer asks for. It also handles reschedules and cancellations in the same thread.

The limit is channel coverage. CloseBot works on text channels: SMS, live chat, email, and messaging inside the connected CRM. There is no voice. If a client needs the phone answered, that's GoHighLevel's Voice AI or a separate voice tool, and the two conversations won't share a memory.

## CloseBot vs GoHighLevel's native Conversation AI

|  | Native Conversation AI | CloseBot |
| --- | --- | --- |
| Where it runs | Inside HighLevel | Separate platform, OAuth connection |
| Billing | Per sub-account: pay-per-use, Growth at $50/mo, or Unlimited at $97/mo under fair use | CloseBot's own usage-based plan, plus AI model costs where applicable |
| How you build | Prompt and settings | Visual job flows, personas, node-level tools |
| Complex branching | Workable, with reported limits | Built for multi-branch conversations |
| Voice | Voice AI available natively | Text channels only |
| Setup time | Lower | Often several hours per agent |
| Best for | Simple FAQs, basic qualification, single-location businesses | Agencies running multi-step qualification and booking across clients |

For one business asking five questions and booking a call, native Conversation AI is enough and it's already inside the subscription. Move to CloseBot when the conversation genuinely branches: existing member versus new prospect, different calendars by service, objections that need different handling at different stages, or tag-based routing across a portfolio of client sub-accounts.

## What the whole stack costs

Four line items stack up:

1. **CloseBot** at $0, $97/month (or $970/year), $397/month, or custom.
2. **AI model usage**, if your account type requires your own provider key.
3. **GoHighLevel** at $97/month for Starter, $297/month for Unlimited, or $497/month for SaaS Pro.
4. **Messaging**, billed through LC Phone for SMS and calls.

On item 2, the documentation has been inconsistent. CloseBot's own 2025 build guide says free and Business plans don't require you to enter an AI provider, while agency accounts supply their own API keys for OpenAI, Anthropic, DeepSeek, Grok, or Gemini, with an optional second provider for instant failover. Later reviews of the platform note that CloseBot's public materials contradict each other on this point, with help documentation describing V2 as requiring your own provider keys. Ask support directly before you quote a client a per-conversation cost, because a bring-your-own-key requirement changes the math on every message.

## Where it breaks, and who shouldn't buy it

- **Text only.** No voice, no phone answering.
- **Build time is real.** A finished agent with a knowledge library and CRM wiring is an afternoon, not twenty minutes, and every client needs its own.
- **Another vendor in the stack.** Uptime, support, and pricing belong to CloseBot. Occasional disconnects that require reauthorizing the source have been reported.
- **Complexity compounds.** The more branches a flow has, the more it needs documentation. Change one node without knowing what depends on it and you can break booking.
- **No refunds.** The 7-day trial and the free plan are the evaluation.

Test negative paths before going live: an opt-out, an off-topic reply, a reschedule, a lead who asks for a human. Don't switch the AI on across an entire lead database on day one. Add one test contact, then one channel, then the client's real traffic.

## FAQ

**Does CloseBot replace GoHighLevel?**
No. GoHighLevel remains the CRM, calendar, pipeline, and messaging layer. CloseBot is a conversational layer on top, billed separately, connected by OAuth.

**Can it answer phone calls?**
No. Text channels only. Use GoHighLevel's Voice AI or another voice tool for calls.

**Can it reschedule and cancel appointments?**
Yes. It checks real calendar availability and handles changes inside the conversation.

**Can one agent cover several sub-accounts?**
Yes. One agent can listen to multiple Sources, and CloseBot allows unlimited sources even on the free plan. All sources attached to the same AI workflow must share the same fields; CloseBot adds missing ones automatically.

**The OAuth window keeps failing. What now?**
Log out of the CRM, clear cookies, log back in, and click Connect again. If it still fails, check that the account you're authorizing actually has permission to install apps on that sub-account.

**Is the free plan enough to run a client?**
For a test, yes. 100 messages a month and a single seat won't survive real lead volume, and the job-flow action cap will block a proper multi-branch build.

**How do I stop the AI replying to old leads?**
Set Source Filters by channel and tag, and apply an `AI Off` tag to any contact a human has claimed.

## Which one to pick

If you run one location, your qualification is five questions, and nobody has asked you for branching logic, stay on GoHighLevel's native Conversation AI and keep the money. If you're an agency deploying agents across client sub-accounts, need different tools available at different stages of a conversation, or want a tag to hand the thread back to a GoHighLevel workflow at exactly the right moment, CloseBot is the layer that does it.

Before you pay, confirm two things on the checkout screen: the current price and message ceiling for the plan you want (the published pages have disagreed on the entry price), and whether your account type requires your own AI provider key. Then start on the free plan, connect one sub-account, and see whether the flow you have in mind survives contact with a real lead: 👉 [Connect your GoHighLevel sub-account to CloseBot](https://app.closebot.com/a?fpr=li87)
