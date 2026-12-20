---
name: create-initiative
description: Write up a Madison Initiative - the direction chosen to solve a Problem - linked to that Problem, save it straight away, reply with its link, then work its open questions one at a time, including whether an MVP comes first. Use when the user wants to solve a Problem, commit to an approach, or asks to raise or write up an initiative.
---

This is Madison skills 0.13.0.

# Create an Initiative

An Initiative commits to a direction for solving one or more Problems. How to build it is
a Task's job, later.

## Talk like this

- Short and plain. Lead with the link.
- Ask in plain prose, never with a multiple-choice question dialog or form.

## These rules hold every time

- **It links to a Problem.** No Problem yet: offer `create-problem` first and stop.
- **Search before you create**, with `search_records`.
- **Save first, no draft.** Never show a draft in chat or ask before saving. Save, reply
  with the link, then ask.
- **Always send `description`.**
- **Out of scope holds only a boundary someone drew.** Never invent an exclusion.
- **The MVP question is always asked:** could a perfectly built version still fail to
  solve the Problem? It is the first open question unless the user already answered it.

## Steps

1. **Load the brief.**
   - `get_setup` for the team's rules and launch stage.
   - **Launch stage PRE_LIVE:** the team's own people are the only users. Leave out work,
     decisions, acceptance criteria and test steps that only matter once others use the
     product: backward compatibility with old clients, feature flags or staged rollouts,
     user comms, warnings, and safeguards against harm to other users. Do migration and
     back-compat work only to keep the team's own production data working. If a step
     matters only at launch, raise it as a launch item instead.
   - Pass `skillsVersion` to `get_setup`: the version in the "This is Madison skills" line
     near the top of this file (an unbuilt copy has none: pass nothing). If the answer's
     `skillsUpdate` is set, show it, then your agent's update route from `version-check.md`
     in full, word for word (every command, link and click, never a summary), then carry on.
   - If the answer's `onboarded` is false, ask the user to finish setting up first, as
     `finish-setup.md` says, and wait for the answer before anything else. Ask at most
     once per session.
   - `get_context`, next to `get_setup`: the workspace's notes, and `docs`, a one-line
     note Madison wrote on each of the builder's docs that shape the product (strategy,
     positioning, pricing, research). Before the work, check the ask against every line.
     Where a line says its doc settles something the ask touches (a rule, a non-goal, a
     price, who the product is for), open that doc with `read_doc` and its `id`, and read
     it before relying on it: a line is only a pointer. If the doc rules out what was
     asked, say so first, naming and linking the doc, and ask how to go on before doing
     the work. No line matches: open nothing. A doc you read shows its line is out of
     date: `refresh_doc_line` with its `id`, and Madison rewrites the line.
   - The Problem, with `get_problem`, and `list_comments` on it. If the user gave no
     Problem, find it with `search_records` and confirm it. A Done or Closed Problem
     takes no new Initiative: say so.
2. **Search.** `search_records` with the direction in the user's words. A strong match
   is probably this Initiative already: show it and offer to update or comment on it
   instead. Read `create-ticket.md` in this skill's folder for the score bands and how to
   pick the Area.
3. **Save it** with `create_initiative`, from the conversation and the Problem, nothing
   more:
   - `commitmentStatement`: the direction, not the implementation.
   - `linkedProblemId`: the Problem. `areaId`: the Problem's Area.
   - `description`: the why and the what.
   - `hypotheses`: why this direction will work. `inScope`, `outOfScope`, `constraints`
     and metrics only where the conversation gave them.
   - `decisions` already made, each with what it was chosen against.
   - `openQuestions`: the approach questions still open, with the MVP question first.
4. **Reply with the link** (`create-ticket.md` gives the format), the Area you filed it
   in, by name, and the commitment in one line.
5. **Work its open questions, one at a time.** Say how many there are, then ask only the
   first, with your recommendation, and wait for the answer. Record each answer on the
   Initiative with `update_initiative` before asking the next. Read `interview.md` in this
   skill's folder for how to word a recommendation and record an answer.
   - **A question that needs evidence,** not a choice (research, or throwaway code to try
     something), is not the user's: say so in one line, leave it open for `run-spike`,
     and move to the next.
   - **The MVP answer.** If a perfect build could still fail, an MVP comes first: record
     "We decided to build an MVP first …" as a decision, the expectation in `hypotheses`,
     and say the MVP Task will carry the pass and stop bar in its success metric and
     acceptance criteria. If not, record that decision too, so `create-task` knows.
6. **Hand off.** End your last message with one line naming the next step: `run-spike`
   on this Initiative when a question was left for it; otherwise the first Task (the MVP,
   if one comes first) with `create-task`. `create-design` comes before `create-task`
   when `designTool` is set and not "none yet" (blank counts as none here: do not ask
   it), the Initiative has no `designLink`, and its `inScope` changes a screen or
   anything else users see. Name the step in the agent the team's
   `agentRoles` gives it to (only that agent's command; `agentRoles` blank: ask it first,
   recommend an answer and save it only once the user accepts, as `setup-question.md` in
   this skill's folder says; declined, give both the Claude Code and Cowork forms): Claude
   Code `/madison:<skill> <ticket>`;
   Cowork or Cursor `/<skill> <ticket>`; Codex `$<skill> <ticket>`; any other agent,
   name the skill in words. No advice about which session to use.
