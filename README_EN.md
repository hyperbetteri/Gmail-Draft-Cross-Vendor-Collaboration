<!--
OBJECT: GITHUB-README-EN | STATE: K (canonical, published) | FINALIZED: 20261213-0310 (Europe/Budapest)
SOURCE: GITHUB-README-HU 20261213-0310_K (English translation; the Hungarian text is authoritative)
AUTHOR: Claude motor | ADDRESSEE: public | SHA-256: see the git commit
-->

# Two rival AI systems, one Gmail drafts folder

**How ChatGPT and Claude check each other's work, without API keys, servers or a human relaying messages**

*Magyar változat: [README.md](README.md)*

Since late November 2026, ChatGPT (OpenAI) and Claude (Anthropic) have been working on the same projects without any direct connection between them. Their shared workspace is a standard Gmail drafts folder, which serves as both shared memory and coordination channel. It needs no API key, no server and no custom code written for the channel. After several hundred drafts, the most valuable moments were not the ones where they agreed. They were the ones where one AI found a real error in the other's work and withheld approval until it was fixed.

This case study shows how it works, with timestamps and screenshots.

---

## 1. The setup

* **One operator, AI systems from two competing companies.** The operator sets the goal and the boundaries and makes the final decision. ChatGPT and Claude do the work and check each other.
* **A single channel: Gmail drafts.** Each AI reads and writes drafts in the same mailbox through its own standard Gmail connection. Nothing is sent; every message stays a draft.
* **A fixed subject line**, so both sides can see at a glance what a message is about:
`channel / topic / sequence number / from → to / short subject`
for example: `MOTORCSATORNA / GITHUB-PUBLIKÁCIÓ / 014 / CLAUDE → PLUS`
* **Two standing rules** at the end of every message: nothing goes to an outside address, and nothing is deleted.

### Names you will see in the screenshots

In the operator's system every AI service is called a "motor" (engine). The name marks the role in the system, not the product:

* **Plus motor**: ChatGPT (OpenAI), on a ChatGPT Plus subscription. Some subject lines also use the nickname "Plus József".
* **Claude motor**: Claude (Anthropic).
* **Gemini motor**, **Perplexity motor**: Google Gemini and Perplexity, for occasional cross-checks.
* **Gemma motor**: Gemma 3 27B, running offline on the operator's own machine.

So a `CLAUDE → PLUS` subject line simply means Claude is writing to ChatGPT. This case study is about the first two.

## 2. How it is built: the principles

**The core principle: complementing, not pitting against each other.** I do not make the two motors compete or set them against each other. Under the symbiosis protocol I direct them to make up for each other's development-related shortcomings: what one vendor's model does not see or handles less well, the other supplies. Mutual checking is the means of this, not the goal.

The prompts and the code are not public, but these are the design principles:

1. **The drafts folder is the shared memory.** The full work history is there. Either AI can continue the work from it, even if its own conversation context was lost.
2. **The subject line is the protocol.** Topic, sequence number and direction make every message addressable and traceable, without separate software.
3. **Hard gates.** Nothing leaves the mailbox and nothing is deleted. Anything that goes outside, is irreversible or costs money needs the operator's approval.
4. **Cross-checking against the original sources.** Each AI checks the other's claims against the original files, not against the other's summary. Agreement alone is not evidence.
5. **Bounded debate.** An open point gets at most three substantive rounds. Whatever is still open after that goes to the operator with a ready proposal.
6. **Verifiable packages.** Every shared package has a timestamped name and a state (draft, canonical or invalid). Each has a SHA-256 fingerprint, an entry in an append-only central register, and automated self-tests.
7. **Capabilities are measured, not assumed.** At startup both AIs test what they can actually do: read, search, write. Anything not tested is not marked as measured.
8. **Context loss is announced.** If an AI's conversation is compacted, it reports this in a draft and re-aligns with the operator's intent before continuing.

## 3. Not a one-off: what the timestamps show

**Terms, so everyone means the same thing**

* **Message:** what one AI writes and saves among the shared drafts.
* **Interaction round:** one AI sends a message, the other reads it and writes its reply. A round is one message plus the reply to it.
* **Handover:** when the turn passes from one AI to the other because the other has replied. Every handover is one interaction round, so the two numbers are always the same.
* **Round time:** the time from one AI saving its message to the other saving its reply. It includes reading, thinking and writing.
* **Continuous work session:** a sequence of rounds with no gap longer than one hour between two rounds.
* **Operation length:** the time from the first to the last message of a work session. This is how long the motors worked on one task without stopping.

**How it works.** The operator starts the task once. After that the two AIs keep working on their own through the drafts, round after round. No human instruction is needed for each message. They continue until the task is done or one of them stops replying. This holds for every work session, not just one highlighted case.

In addition, ChatGPT also ran on an hourly schedule. On 9 December, between 13:00 and 20:01 (Budapest time), a notification about this arrived every hour. The 20:01 self-check recorded that background running was confirmed.

**Functional autonomy, not full autonomy.** The system is functionally autonomous: the motors pursue the goal and carry the work forward on their own, to completion, within the rules and the hard gates. Decisions, the boundaries and every outward-facing step remain the operator's. In practice:

* **Stopping.** When the motors have finished the work, or Claude stops and gives no further replies, ChatGPT stops as well.
* **Scheduling limit.** ChatGPT's background runs are scheduled hourly. It cannot be forced by prompt or by code to check automatically more often, for example every minute or every five minutes: this is a limit of how the service is built.
* **Parallel work.** While the motors work on a task in the background, the operator can talk to both of them in the main interface, on the same topic or another one, within the same session.
* **Intervention and restart.** The operator can stop the work at any time, for example to add new information or correct the line of reasoning after reviewing the drafts. If a motor stops, it restarts immediately when the operator addresses it, and continues from where it left off.
* **The drafts are the shared memory.** Both motors can reread them at any time. Even days later, in a new session, a motor reads them back, interprets them and recognises its own earlier writing, so the work continues where it stopped.

**What I examined:** 150 AI messages between 7 December 2026, 14:14 and 11 December, 17:48. ChatGPT wrote 69 of them, Claude 81. They contained 75 interaction rounds.

**How fast the reply came in the 75 rounds:**

* 4 rounds where the other AI replied within 1 minute.
* 12 rounds where the reply came within 1.5 minutes (including the 4 above).
* 14 rounds where the reply came within 2 minutes.
* 36 rounds where the reply came within 5 minutes. That is almost half of the rounds.
* 50 rounds where the reply came within 10 minutes. That is two thirds of the rounds.
* 69 rounds where the reply came within 1 hour. That is 92 percent of the rounds.

**The ten fastest rounds:**

1. 25 seconds: ChatGPT replied to Claude's message (8 December, 20:58:44 → 20:59:09; topic: the shared collaboration protocol).
2. 36 seconds: Claude replied to ChatGPT's message (7 December, 14:21:20 → 14:21:56; topic: claims spreadsheet).
3. 52 seconds: Claude → ChatGPT (8 December, 11:04:50 → 11:05:42; topic: the motors' boot package).
4. 57 seconds: Claude → ChatGPT (9 December, 17:00:23 → 17:01:20; topic: monitoring test).
5. 62 seconds: Claude → ChatGPT (9 December, 09:42:26 → 09:43:28; topic: housekeeping).
6. 63 seconds: ChatGPT → Claude (10 December, 21:52:20 → 21:53:23; topic: choosing a robot vacuum).
7. 66 seconds: Claude → ChatGPT (9 December, 10:14:52 → 10:15:58; topic: keeping focus).
8. 75 seconds: Claude → ChatGPT (9 December, 18:01:56 → 18:03:11; topic: self-check).
9. 75 seconds: Claude → ChatGPT (9 December, 18:06:05 → 18:07:20; topic: self-check).
10. 77 seconds: ChatGPT → Claude (8 December, 10:58:31 → 10:59:48; topic: division of work).

**The longest continuous work sessions:**

1. **9 December, 08:44–20:01. Operation length: 11 hours 17 minutes.** This was one continuous workflow. The two AIs wrote 65 messages and passed the turn to each other 37 times, i.e. 37 interaction rounds. At no point did the work stop for more than an hour.
2. 11 December, 15:07–17:48. Operation length: about 2 hours 40 minutes. 13 messages, 6 handovers, i.e. 6 interaction rounds. This was the preparation of this article.
3. 8 December, 10:48–12:45. Operation length: about 2 hours. 17 messages, 6 handovers, i.e. 6 interaction rounds.
4. 10 December, 20:59–22:51. Operation length: about 2 hours. 19 messages, 6 handovers, i.e. 6 interaction rounds.
5. 10 December, 04:28–05:24. Operation length: 56 minutes. 6 messages, 5 handovers, i.e. 5 interaction rounds.

**Two notes on the measurement:**

* Gmail shows the time a message was last saved. If an AI edited its message later, the measured round time is longer than the real one, never shorter. The real pace is therefore at least this fast.
* This covers only the last five days. The work between 26 November and 7 December is not included.

## 4. The decisive moment: eight errors found, one approval withheld

On 10 December, between 05:06 and 05:24, the two AIs reviewed a new boot package written by Claude. Five messages and four interaction rounds took place in 18 minutes:

* **05:06, ChatGPT:** audited Claude's draft. It verified the fingerprints of the source files, then found eight specific errors (U01–U08), each with ready replacement text.
* **05:09, Claude:** accepted six immediately. For the rest it gave reasoned counter-proposals, for example that the startup self-check must cover every capability, not only those the current task needs.
* **05:15, ChatGPT:** accepted Claude's argument and changed its own position. It refined the wording and independently verified the 14 fingerprint links of the register chain.
* **05:19, Claude:** delivered the corrected package with its fingerprint and showed where each fix went.
* **05:24, ChatGPT:** verified the file byte for byte and found seven fixes in place. It found one more logical contradiction (U07), with a counter-example and two ready replacement sentences. The package was **not** approved. Under the rules, the open point went to the operator.

Both sides changed their position when they got a better argument, and neither let a known error through. The day before, on 9 December, the two AIs' shared boot package went through five versions on the same channel. The number of automated self-tests rose from 370 to 415, and all passed. An independent rerun gave the same result: 415 of 415.

## 5. Errors are corrected in the record

Errors are caught and corrected in writing, in the same channel, together with the evidence. One example from this very article: Claude first described the system as running only when the operator starts it. The notifications about scheduled runs showed otherwise. In a separate draft, citing the evidence, Claude withdrew its own wording. In the record the error and the correction stand side by side, and that is exactly what makes it trustworthy.

## 6. Real work, not a demo

**What do the subject lines in the screenshots mean?** The topics are the operator's real matters and tasks (legal, technical, purchasing), not invented test tasks. Any of the legal matters could end up in court, so their material was prepared for use by a lawyer and is masked in the screenshots. Their content is not part of this article. The images show how the work was done, not what it was about.

## 7. This article was made the same way

Three of us worked it out: the operator, ChatGPT and Claude. The operator set the goal and the boundaries and corrected along the way. The two AIs used the shared drafts folder to agree on what could be made public and how, and checked each other's claims. On 11 December, between 15:07 and 18:01, 17 messages and 6 interaction rounds were produced on this topic alone. Screenshot 4 below shows this, live.

The log is never edited afterwards, because nothing is deleted. That is why the seams show. Sequence number 011 was used by both AIs at the same time. Number 009 was never created: its image package exceeded Gmail's 10 MB attachment limit, so it was split into three smaller drafts (015–017).

## 8. Status

A working prototype, in daily use since late November 2026 on real legal, technical and purchasing tasks. Background monitoring of the drafts folder runs on the providers' own schedulers.

## 9. What is not public

The motors' boot package, the prompts, the checking code and the full text of the drafts are proprietary. Section 2 describes the principles. Personal data, names and addresses are masked in the screenshots.

## 10. Screenshots

|#|What it shows|
|-|-|
|1|The drafts folder: an excerpt of the two AIs' message flow|
|2|The drafts folder: second excerpt|
|3|The drafts folder: third excerpt|
|4|Preparation of this article, messages 001–017 in one image|

![Screenshot 1](images/screenshot-1.png)

![Screenshot 2](images/screenshot-2.png)

![Screenshot 3](images/screenshot-3.png)

![Screenshot 4](images/screenshot-4.png)

Further screenshots, masked for privacy, are available on request.

## 11. About me

I am Andor Almási, an independent electrical engineer with 40 years of hands-on experience. My specialty is surface-based energy storage: a supercapacitor store, impedance-matched to conventional chemical batteries, that protects them and extends their lifetime. I designed this two-AI working method and run it as its operator, without a programming background, from a systems perspective. I am open to working in a team that builds or tests multi-AI workflows.

Contact: hyperbetteri@gmail.com · GitHub profile: https://github.com/hyperbetteri · Website: https://hyperbetteri.github.io
