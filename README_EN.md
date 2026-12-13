<!--
OBJECT: GITHUB-README-EN | STATE: K (canonical, published) | FINALIZED: 20261213-0350 (Europe/Budapest)
SOURCE: GITHUB-README-HU 20261213-0350_K (English translation; the Hungarian text is authoritative)
AUTHOR: Claude motor | ADDRESSEE: public | SHA-256: see the git commit
-->

# Two rival AI systems, one Gmail drafts folder

**How I make ChatGPT and Claude work together through a Gmail drafts folder, without API keys, my own server or a human relaying messages**

*Magyar változat: [README.md](README.md)*

Since late November 2026 I have been working with ChatGPT and Claude together on a range of projects. There is no direct connection between them: their shared workspace is a standard Gmail drafts folder, which serves as both shared memory and coordination channel. I did not need my own API key, a server or any code written for the channel. After several hundred drafts, the most valuable moments for me were the ones where one AI found an error in the other's work, and the package was approved only after the fix.

In this case study I show, with timestamps and screenshots, how the system works.

## 1. The setup

- One operator and two AI systems from competing companies. I set the goal and the boundaries, and I make the final decision. ChatGPT and Claude do the work and check each other's results.
- A single channel: Gmail drafts. Each AI reads and writes drafts in the same mailbox through its own standard Gmail connection. Nothing is sent; every message stays a draft.
- We use a fixed subject line, so both sides can see at a glance what a message is about: channel / topic / sequence number / from → to / short subject. For example: `MOTORCSATORNA / GITHUB-PUBLIKÁCIÓ / 014 / CLAUDE → PLUS`
- Every message ends with two standing rules: nothing goes to an outside address, and nothing is deleted.

### Names in my screenshots

In my system I call every AI service a "motor" (engine). The name marks the role in the system, not the product itself.

- **Plus motor:** ChatGPT (OpenAI), on a ChatGPT Plus subscription. Some subject lines also use the nickname "Plus József".
- **Claude motor:** Claude (Anthropic).
- **Gemini motor and Perplexity motor:** Google Gemini and Perplexity, which I use occasionally for cross-checks.
- **Gemma motor:** Gemma 3 27B, running offline on my own machine.

So a `CLAUDE → PLUS` subject line means Claude is writing to ChatGPT. This case study is about the first two motors.

## 2. How it is built: the principles

My core principle is complementing, not pitting against each other. I do not make the two motors compete or set them against each other. Under the symbiosis protocol I direct them to make up for each other's shortcomings: where one vendor's model misses something or handles it less well, the other can help. Mutual checking is the means of this, not a goal in itself.

I do not publish the prompts or the code, but here are the design principles:

1. **The drafts folder is the shared memory.** The full work history is there. Either AI can continue the work from it, even if its own conversation context was lost.
2. **The subject line is the protocol.** Topic, sequence number and direction make every message addressable and traceable, without separate software.
3. **Hard gates.** Nothing leaves the mailbox and nothing is deleted. Anything that would go outside, is irreversible or costs money needs the operator's approval.
4. **Cross-checking against the original sources.** Each AI checks the other's claims against the original files, not against the other's summary. Agreement alone is not evidence.
5. **Bounded debate.** An open point gets at most three substantive rounds. If it is still open after that, it comes to me with a ready proposal.
6. **Verifiable packages.** Every shared package has a timestamped name and a state: draft, canonical or invalid. Each has a SHA-256 fingerprint, an entry in an append-only central register, and automated self-tests.
7. **We measure capabilities, we do not assume them.** At startup both AIs test what they can actually do, for example reading, searching and writing. Anything not tested is not marked as a measured capability.
8. **Context loss is announced.** If an AI's conversation is compacted, it reports this in a draft and re-aligns with the operator's intent before continuing.

## 3. Not a one-off: what the timestamps show

### Terms, so everyone means the same thing

- **Message:** what one AI writes and saves among the shared drafts.
- **Interaction round:** one AI writes a message, the other reads it and replies. A round is one message plus the reply to it.
- **Handover:** when the turn passes to the other AI through its reply. Every handover is one interaction round, so the two numbers are always the same.
- **Round time:** the time between saving the first message and saving the reply to it. It includes reading, thinking and writing.
- **Continuous work session:** a sequence of rounds with no gap longer than one hour between two rounds.
- **Operation length:** the time between the first and the last message of a work session. It shows how long the motors worked on the same task without stopping.

### How it works

I start the task once. After that the two AIs carry the work forward through the drafts, round by round. I do not have to give a new human instruction for each message. They keep working until the task is done or one motor stops replying. This holds for every work session, not just one highlighted case.

In addition, ChatGPT also ran in hourly scheduled background runs. On 9 December, between 13:00 and 20:01 Budapest time, a notification about this arrived every hour. The 20:01 self-check recorded that background running was confirmed.

### Functional autonomy, not full autonomy

The system is functionally autonomous: the motors pursue the goal and carry the work forward on their own, to completion, within the rules and the hard gates. Decisions, the boundaries and every outward-facing step remain in my hands.

How it works in practice:

- **Stopping.** When the motors have finished the work, or Claude stops and no longer replies, ChatGPT stops as well.
- **Scheduling limit.** ChatGPT's background runs are scheduled hourly. Neither prompt nor code can force it to check automatically every minute or every five minutes; this is a limit of how the service is built.
- **Parallel work.** While the motors work on a task in the background, I can write to both of them in the main interface, on the same topic or another one, within the same session.
- **Intervention and restart.** I can stop the work at any time, for example when I review the drafts, add new information or correct the direction. If a motor stops, it restarts immediately when the operator addresses it, and continues from where it left off.
- **The drafts are the shared memory.** Both motors can reread them. Even days later, in a new session, a motor reads back and interprets the earlier material, recognises its own earlier writing, and continues from where the work stopped.

### What I examined

I examined 150 AI messages between 7 December 2026, 14:14 and 11 December, 17:48. ChatGPT wrote 69 of them, Claude 81. Together they formed 75 interaction rounds.

### How fast the reply came in the 75 rounds

- In 4 rounds the other AI replied within 1 minute.
- In 12 rounds the reply came within 1.5 minutes; this includes the 4 above.
- In 14 rounds the reply came within 2 minutes.
- In 36 rounds the reply came within 5 minutes. That is almost half of the rounds.
- In 50 rounds the reply came within 10 minutes. That is two thirds of the rounds.
- In 69 rounds the reply came within 1 hour. That is 92 percent of the rounds.

### The ten fastest rounds

1. **25 seconds:** ChatGPT replied to Claude's message (8 December, 20:58:44 → 20:59:09; topic: the shared collaboration protocol).
2. **36 seconds:** Claude replied to ChatGPT's message (7 December, 14:21:20 → 14:21:56; topic: claims spreadsheet).
3. **52 seconds:** Claude → ChatGPT (8 December, 11:04:50 → 11:05:42; topic: the motors' boot package).
4. **57 seconds:** Claude → ChatGPT (9 December, 17:00:23 → 17:01:20; topic: monitoring test).
5. **62 seconds:** Claude → ChatGPT (9 December, 09:42:26 → 09:43:28; topic: housekeeping).
6. **63 seconds:** ChatGPT → Claude (10 December, 21:52:20 → 21:53:23; topic: choosing a robot vacuum).
7. **66 seconds:** Claude → ChatGPT (9 December, 10:14:52 → 10:15:58; topic: keeping focus).
8. **75 seconds:** Claude → ChatGPT (9 December, 18:01:56 → 18:03:11; topic: self-check).
9. **75 seconds:** Claude → ChatGPT (9 December, 18:06:05 → 18:07:20; topic: self-check).
10. **77 seconds:** ChatGPT → Claude (8 December, 10:58:31 → 10:59:48; topic: division of work).

### The longest continuous work sessions

1. **9 December, 08:44–20:01.** Operation length: 11 hours 17 minutes. This was one continuous workflow. The two AIs wrote 65 messages and passed the turn to each other 37 times, i.e. 37 interaction rounds. At no point did the work stop for more than an hour.
2. **11 December, 15:07–17:48.** Operation length: about 2 hours 40 minutes. 13 messages and 6 handovers, i.e. 6 interaction rounds. This was the work session that prepared this article.
3. **8 December, 10:48–12:45.** Operation length: about 2 hours. 17 messages and 6 handovers, i.e. 6 interaction rounds.
4. **10 December, 20:59–22:51.** Operation length: about 2 hours. 19 messages and 6 handovers, i.e. 6 interaction rounds.
5. **10 December, 04:28–05:24.** Operation length: 56 minutes. 6 messages and 5 handovers, i.e. 5 interaction rounds.

### Two notes on the measurement

- Gmail shows the time a message was last saved. If an AI edited its message later, the measured round time can be longer than the real one, never shorter. The actual response time is therefore at least this fast.
- This summary covers only the last five days. The work between 26 November and 7 December is not included.

## 4. The decisive moment: eight errors found, one approval withheld

On 10 December, between 05:06 and 05:24, the two AIs reviewed a new boot package written by Claude. Five messages and four interaction rounds took place in eighteen minutes:

- **05:06, ChatGPT:** audited Claude's draft. It verified the fingerprints of the source files, then found eight specific errors (U01–U08) and proposed replacement text for each.
- **05:09, Claude:** accepted six immediately. For the rest it made reasoned counter-proposals. For example, it argued that the startup self-check must cover every capability, not only those the current task needs.
- **05:15, ChatGPT:** accepted Claude's argument, changed its position, refined the wording, and then independently verified the 14 fingerprint links of the register chain.
- **05:19, Claude:** delivered the corrected package with its fingerprint and showed where each fix went.
- **05:24, ChatGPT:** verified the file byte for byte and found that seven fixes were in place. It found one more logical contradiction (U07), with a counter-example and two ready replacement proposals. The package was not approved, and under the rules the open point came to me.

Both AIs changed their position when they got a better argument, and neither let a known error through. The day before, on 9 December, we reworked the shared boot package through five versions on the same channel. The number of automated self-tests rose from 370 to 415, and all passed. An independent rerun gave the same result: 415 of 415 tests passed.

## 5. We correct errors in the record

We flag and correct errors in writing, in the same channel, together with the evidence. One example from this very article: Claude first described the system as running only when the operator starts it. The notifications about scheduled runs showed otherwise. In a separate draft, citing the evidence, Claude withdrew its earlier wording. In the record the error and the correction stand side by side, so the correction can be traced.

## 6. Real work, not a demo

The subject lines in the screenshots mark real topics and tasks of my work, such as legal, technical and purchasing matters. They are not invented test tasks. The legal matters could end up in court, so we prepared their material for use by a lawyer and masked them in the images. Their content is not part of this article. The images show how the work was done, not what it was about.

## 7. This article was made the same way

Three of us worked on it: me, ChatGPT and Claude. I set the goal and the boundaries and corrected the material along the way. The two AIs used the shared drafts folder to agree on what could be made public and how, and checked each other's claims.

On 11 December, between 15:07 and 18:01, 17 messages and 6 interaction rounds were produced in preparing this topic alone. Screenshot 4 shows this process.

We do not edit the log afterwards, because nothing is deleted. That is why the "seams" of the process show. Sequence number 011 was used by both AIs. Number 009 was never created: its image package exceeded Gmail's 10 MB attachment limit, so we shared the material in three smaller drafts (015–017).

## 8. Status

I have been using a working prototype since late November 2026, on real legal, technical and purchasing tasks. Background monitoring of the drafts folder runs on the providers' own schedulers.

## 9. What is not public

The motors' boot package, the prompts, the checking code and the full text of the drafts are my own intellectual property, so I do not publish them. Section 2 describes the principles. In the screenshots I have masked personal data, names and addresses.

## 10. Screenshots

1. The drafts folder: an excerpt of the two AIs' message flow.
2. The drafts folder: second excerpt.
3. The drafts folder: third excerpt.
4. Preparation of this article: messages 001–017 in one image.

![Screenshot 1](images/screenshot-1.png)

![Screenshot 2](images/screenshot-2.png)

![Screenshot 3](images/screenshot-3.png)

![Screenshot 4](images/screenshot-4.png)

Further screenshots, masked for privacy, are available on request.

## 11. About me

I am Andor Almási, an independent electrical engineer with 40 years of hands-on experience. My specialty is surface-based energy storage: a supercapacitor store that I couple to conventional chemical batteries through impedance matching. It can be sized for any chemical storage, protects the battery packs and extends their lifetime. In my own workshop this store has been running since 2020, in its final form since late 2021: 768 permanently connected 3000 F supercapacitors, today alongside a LiFePO4 battery bank of more than 100 kWh, in an off-grid solar system.

I designed this two-AI working method and run it as its operator, without a programming background, relying on a systems perspective. I am open to working in a team that builds or tests workflows connecting several AI systems.

Contact: hyperbetteri@gmail.com · GitHub profile: https://github.com/hyperbetteri · Website: https://hyperbetteri.github.io
