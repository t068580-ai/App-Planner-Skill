# App Planner Skill

A skill for Claude that turns an app idea into a clear plan before any code is written.

You tell Claude your idea. Claude asks you smart questions, then writes three documents:
what to build, how to build it step by step, and the rules for building it.

**This skill writes no code.** It only plans.

---

## What it does

The skill works in three steps. After each step, Claude shows a short summary and asks before moving on.

| Step | File it writes | What is inside |
|---|---|---|
| 1. Interview → PRD | `docs/PRD.md` | The problem, the users, features, screens, data, what is out of scope, how to measure success, and open questions |
| 2. Build plan | `docs/PLAN.md` | The tech stack, small milestones in build order, the database tables, and which decisions block which milestone |
| 3. Rules for building | `CLAUDE.md` | A short file (under 40 lines) that tells Claude how to build the app one milestone at a time |

### Step 1: The interview

Claude asks up to 4 multiple-choice questions per round, usually for 4 to 6 rounds.
Every option explains its **trade-off**: what it costs or what it risks.

The questions go after the hard parts most people forget, for example:

- Two people buying the last seat at the same time
- Refunds, and whether the commission is refunded too
- Who holds the money, and when the seller gets paid
- What happens when the seller cancels (weather, sickness, low demand)
- Blocking phone numbers in chat, and how people reach each other in an emergency
- Local details: payment methods, laws, languages, right-to-left text, money format (for example, KWD has 3 decimals)

Each round builds on your last answers. If you skip a question, Claude picks a safe default and lists it under **Open questions** so you can change it later.

### Step 2: The build plan

Each milestone is small and has:

- `- [ ]` a checkbox to tick when it is done
- What gets built, and which tables it adds
- **Try it:** something a person can open and use, including the hard case
- **Commit:** the commit message for that milestone

Third-party services you have not chosen yet (payments, SMS) get a fake stand-in first, so the build is never blocked.

### Step 3: CLAUDE.md

A short rule file for future Claude sessions:

1. One milestone at a time.
2. Plan before you build, and get the user's OK.
3. After each milestone: test it, explain it in simple words, commit, push, and tick it in the plan.
4. Never change the PRD without asking.

---

## Why it is useful

- **You find the hard problems early.** Refunds, double bookings and payouts are cheap to fix on paper and expensive to fix in code.
- **You learn while you answer.** Every option shows its trade-off, so you understand what you are choosing.
- **Claude builds better.** With a PRD, a plan and a rule file, Claude works one small step at a time instead of guessing what you want.
- **You can always check progress.** Every milestone ends with something you can open and try, and a checkbox you can tick.
- **It is easy to read.** All documents use simple English, short sentences and tables.

It works best for apps with real users and real money: marketplaces, booking apps, SaaS products and internal tools.

---

## How to install

### Claude Code

Copy the `app-planner-coded` folder into your skills folder:

- For all your projects: `~/.claude/skills/app-planner-coded/`
- For one project only: `.claude/skills/app-planner-coded/` inside that project

```bash
git clone https://github.com/t068580-ai/App-Planner-Skill.git
cp -r App-Planner-Skill/app-planner-coded ~/.claude/skills/
```

### Claude app (claude.ai or desktop)

Download [`app-planner-coded.skill`](app-planner-coded.skill), then upload it in the Skills section of Claude's settings.

---

## How to use it

Open a new, empty project folder and say something like:

- "Plan my app"
- "Help me write a PRD for a booking app"
- "I have an idea for a marketplace for dive trips. Can you plan it?"

In Claude Code you can also type `/app-planner-coded`.

If `docs/PRD.md` already exists, Claude reads it and offers to start from step 2.

---

## What is in this repo

| File | What it is |
|---|---|
| [`app-planner-coded/SKILL.md`](app-planner-coded/SKILL.md) | The main instructions Claude follows |
| [`app-planner-coded/questions.md`](app-planner-coded/questions.md) | The interview question bank, round by round |
| [`app-planner-coded/templates.md`](app-planner-coded/templates.md) | Templates for `PLAN.md` and `CLAUDE.md` |
| [`app-planner-coded.skill`](app-planner-coded.skill) | The same three files zipped, ready to upload to the Claude app |

If you edit the files in the folder, zip the folder again to update the `.skill` file.
