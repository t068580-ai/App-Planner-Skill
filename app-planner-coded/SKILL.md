---
name: "app-planner-coded"
description: Plan a new app from an idea, in three steps - interview the user and write docs/PRD.md, turn it into a milestone build plan in docs/PLAN.md, then write a short CLAUDE.md. Use when the user wants to plan, scope or spec a new app, product or platform, write a PRD, make a build plan, or says "plan my app" or "/app-planner-coded". Writes no code.
---

# App Planner

Turns an app idea into three documents, one step at a time:

1. **docs/PRD.md**: what we build and why (from an interview)
2. **docs/PLAN.md**: milestones, tables and stack
3. **CLAUDE.md**: short rules for building it

**Never write app code, install packages or set up projects during this skill.** Only the three documents.

Finish each step and show a short summary. Then ask before starting the next step. If the user asks for only one step, do only that one. If docs/PRD.md already exists, read it and offer to start from step 2.

Write all three documents in **simple English**: short sentences, plain words, tables where they help. The reader may speak English as a second language.

---

## Step 1: Interview, then PRD

### How to interview
- Use the AskUserQuestion tool. Ask **up to 4 questions per round**, multiple choice where possible, 2 to 4 options each.
- Give each option a one-line description of its **trade-off** (what it costs, what it risks). This is where the user learns.
- **Don't ask obvious questions.** Dig into the hard parts the user may not have thought of. See [questions.md](questions.md) for the question bank.
- **Each round builds on the last answers.** Follow the trouble each answer creates. For example:
  - Full online payment → who holds the money, refunds, payouts
  - Instant booking → how to stop unqualified users without a manual check
  - Credit usable anywhere → who pays the other seller
  - Blocking phone numbers in chat → how users reach each other in an emergency
- Make the questions fit the user's domain and country. Use real local names: payment methods, places, laws, languages.
- Before each round, say in one short line what it covers.
- Read "Other" answers carefully. They often change the design. For example, "keep some seats for walk-in customers and sell the rest in the app" can replace all the given options.
- **Skipped or "no preference" answers:** don't ask again. Pick the safest sensible default, write it into the PRD marked "(Default — see Open questions)", and list it under Open questions.
- Usually 4 to 6 rounds. Stop when the hard parts are covered or the user starts skipping, then write the PRD.

### PRD sections (in this order)
1. **Problem**: how people do it today, and what goes wrong for each side.
2. **Users**: a table of each user type (who they are, main need), plus notes on who is *not* included.
3. **What each user can do**: one list per user type, including admin.
4. **Features**: **First version** (grouped, specific: numbers, timers, rules) and **Later versions**.
5. **Screens**: numbered list per app or role.
6. **Data**: a table of main items and their key fields, plus notes on sensitive data.
7. **Out of scope**: for the first version.
8. **Success**: a table of goal, measure and target (mark as proposed if the user didn't set them).
9. **Open questions**: grouped (money, safety and trust, product, launch).

Add details the user didn't ask about but will need. Then **list them in your reply** so the user can disagree. Examples: holding a seat during payment, saving the cancellation policy on each booking, an emergency contact when chat blocks phone numbers.

### Reply after the PRD
Start with "I wrote the PRD to docs/PRD.md". Then give a short summary of the main decisions, the things you added, the defaults you chose for skipped answers, and the most urgent open questions.

---

## Step 2: Build plan → docs/PLAN.md

If the user hasn't named a stack, ask once with AskUserQuestion (suggest one that fits). See [templates.md](templates.md) for the structure.

- **How the pieces fit**: a table of each part, the tool and what it does. Add a folder layout.
- **Rules for the whole build**: money format, time zones, languages/RTL, security (for example RLS), test data, and a plan for undecided items (a fake provider for an undecided third party, a settings table for undecided numbers).
- **Milestones**: small, grouped into phases, in build order. Each one has:
  - `- [ ]` checkbox and a name
  - What gets built (short bullets) and which tables it adds
  - **Try it:** something a person can open and use, including a check of the hard case (two people booking the last seat, the wrong user being blocked)
  - **Commit:** a short commit message
- Start with project setup and languages. Use fake stand-ins for third parties until a later milestone. End with an admin milestone, a launch milestone and a pilot milestone.
- **Tables**: grouped, with a table of each one and what it stores. Note shared columns and units once at the top.
- **Decisions needed before certain milestones**: link the PRD's open questions to the milestone they block. Note any assumptions you made.

Reply with the number of milestones, the phases, the number of tables, and the choices the user should know about.

---

## Step 3: CLAUDE.md

Under 40 lines. Use the template in [templates.md](templates.md):
- A one-line description of the app
- Links to docs/PRD.md and docs/PLAN.md
- The stack and folders
- **How to work** (use these unless the user gives their own):
  1. One milestone at a time.
  2. Plan before you build, and get the user's OK.
  3. After each milestone: check it works with its "Try it" step, explain the changes in simple words, commit and push, and tick it in PLAN.md.
  4. Never change docs/PRD.md without asking the user.
- **Rules from the plan**: the 4 to 6 rules every session must follow.

If there's no git repo or remote yet, tell the user that push won't work until setup.

---

## Task list
Keep a short task list for the step you're on. End each step by offering the next one.
