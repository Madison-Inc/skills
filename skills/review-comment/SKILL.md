---
name: review-comment
description: Explain another agent's comment on a Madison ticket (an exploration, a review, a proposal) in plain words with a recommendation for each open decision, then post the reply and record the decisions once the user approves. Use when the user asks what a comment means, or to review or answer one.
---

This is Madison skills 0.13.0.

# Review a comment

A second opinion on work another session did. The review itself runs in a **fresh
subagent**, never in the session that wrote the comment, so it is not marking its own
homework. If your agent has no subagents and this session wrote or discussed the comment,
ask the user to run this skill in a new session, and stop. In a new session with no
subagents, do step 2's review yourself, from the ids alone.

## Talk like this

- Short and plain. Lead with the answer. No jargon without a plain gloss.
- Ask in plain prose, never with a multiple-choice question dialog or form.

## Steps

1. **Find the comment.**
   - `get_setup`, passing `skillsVersion`: the version in the "This is Madison skills"
     line near the top of this file (an unbuilt copy has none: pass nothing). If the answer's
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
   - `list_comments` on the ticket the user names. The target is the latest agent comment
     unless the user names another. Note its id.
2. **Review it in a subagent.** Give a fresh subagent the ticket id, the comment id and
   these instructions, and have it return the review as text. It does not talk to the user
   and does not write to Madison.
   - Fetch the ticket with `includeSuperseded: true` (so it never recommends something
     already decided against), `get_setup`, and the thread for context.
   - Check each claim the recommendations depend on, in the code or in Madison, and mark
     any it could not check as the comment's claim, unverified.
   - Return three parts: **The problem** (two or three plain sentences); **The findings**
     (short bullets, each saying what it means for the user); **Decisions** (numbered:
     the question in one line, **Recommend: X**, one line of why, and where it disagrees
     with the comment's own recommendation). Rank by best outcome, never by effort.
     Pre-live, never recommend caution for users who do not exist.
3. **Show the review** to the user as it came back. Then wait. Do not write anything to
   the ticket until the user has answered.
4. **Once approved,** in this session:
   - Post one reply under the reviewed comment (`create_comment` with `parentId`) giving
     each answer, @mentioning the comment's author by the handle `list_comments` returned.
   - Record each answer as a `decisions` entry on the ticket ("We decided …", with
     `chosenAgainst`), and remove the open questions it answers. Ticket admin (status,
     priority, splitting work) goes in the reply, not in decisions.
5. **Hand off.** End your last message with one line naming the next step and the agent
   that runs it, from the team's `agentRoles` (only that agent's command; `agentRoles`
   blank: ask it first, recommend an answer and save it only once the user accepts, as
   `setup-question.md` in this skill's folder says; declined, give both the Claude Code
   and Cowork forms). For a Task or Bug: `build` once
   its decisions are settled, or `explore` again if the reply raised new questions about the code. For a Problem or Initiative:
   writing the next ticket down the chain. Give the exact command where there is a
   Madison skill for it: Claude Code
   `/madison:<skill> <ticket>`; Cowork or Cursor `/<skill> <ticket>`; Codex
   `$<skill> <ticket>`; any other agent, name the skill in words.
   No advice about which session to use.
