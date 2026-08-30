# Agentic AI Definitions Cheat Sheet

## What this note is for

This is a cheat sheet of **agentic AI definitions** for AutoReiv. It names the basic pieces of an AI agent system and explains each one in full sentences, so the words stay usable as a reference while you learn and while you design.

Every explanation below uses **Okta Admin** as the example agent. Okta Admin is a specialist whose job is to administer an Okta identity system: creating users, assigning groups, sending invites, and similar work. When a later section talks about a skill, a tool, or memory, picture Okta Admin doing that work. The same definitions apply to any other agent. Okta Admin is only the frame of mind, so the ideas stay concrete.

This note is not a product comparison. It only defines the ideas. **Three words to keep apart:** **workflow** (the recipe) vs **job** (this run) vs **phase** (a chapter of a job, not the steps of a skill, not a ReAct turn). Skills have **steps**. The ReAct loop has **turns**.

Each heading uses the same pattern: what it is, when to use, comprises, **practical implementations** (what this looks like when you go to build it: a function, a file, a loop, a row in a table), tradeoffs, and notes. Empty **Notes** under each heading are for your own comments.

---

## Agent

- **What it is:** An **agent** is a named specialist. It is the *who*. Okta Admin is an agent. It has its own name, its own written instructions (what it is for, how it should behave, what it must not do), the list of actions it is allowed to take, the list of how-tos it is allowed to open, and, when memory exists, a brain that belongs to it alone.

  You talk to Okta Admin when you want that kind of work done. You do not talk to "user provisioning" (that is a how-to) and you do not talk to "create-user" (that is one action). An agent is not a single button, and it is not a procedure. If every Okta-related how-to and every Okta-related action is stuffed into one giant Okta Admin document, the agent has been mixed up with skills and tools.

- **When to use:** Use an agent when there is a dedicated role that needs its own instructions, its own brain, and its own list of tools. Create another agent when the *role* is different (Okta Admin is not the same job as a coding agent that works in git), or when this agent's tool list has become large enough that the model is carrying too many actions at once. Splitting agents is how you keep each specialist focused. It is not how you invent extra names for the same job.

- **Comprises:**
  - A name (Okta Admin).
  - Instructions and purpose (what this specialist is for, and how it should work).
  - The list of **tools** this agent is allowed to call (for Okta Admin: create-user, assign-group, send-invite, and similar actions).
  - The list of **skills** this agent is allowed to open (for Okta Admin: user provisioning, offboarding, and similar how-tos).
  - **Memory** that belongs to this agent, when memory exists (Okta Admin's brain is not the coding agent's brain).

- **Practical implementations:**
  - A named profile: instructions plus the lists of skills and tools this specialist may use.
  - A row in an agent registry (the Chat dropdown is one view of that list).
  - Not a Python script, not a playbook, and not a single API call.

- **Tradeoffs / when to diverge:** One action with no role around it is a **tool** (create-user), not a new agent. A how-to that tells several tools what order to run in is a **skill** (user provisioning), not a new agent. Do not add a second agent only to hang more tools on the same role. If Okta Admin's tool list is large, first ask whether those tools belong to a different role. If they still belong to Okta Admin, you may still split when the list is large; that is a size decision, not a new job title for its own sake.

- **Notes:**

---

## Skill

- **What it is:** A **skill** is a how-to, a **runbook**, for one kind of job. It is not the worker, and it is not the button. For Okta Admin, **user provisioning** is a skill. That runbook says the order of work (create the user, then assign the group, then send the invite), what to watch for (the user already exists, the group name is wrong, the invite bounced), and how you know the work succeeded (the user is in Okta, in the right group, and has an invite).

  The usual file for a skill is a markdown runbook, often named `SKILL.md`. The file is the procedure. It does not *be* Okta Admin, and it does not *be* the create-user action.

  A skill is not a bundle of many how-tos packed together, and it is not a second copy of the tool list. If "Okta Admin" is written as one giant skill that tries to cover every Okta job, that is the agent and many skills collapsed into the wrong object.

- **When to use:** Use a skill when several tools must be used in a specific way, and the tool's own name and short description are not enough. Okta Admin can already *call* create-user. It still needs user provisioning to know *when* to call it, *what to do next*, and *how to tell that it worked*. If there is only one action and no procedure, you do not need a skill. You need the tool.

- **Comprises:**
  - A **name** and a **short description**. These are what the agent sees first, every turn, for each skill it is allowed to use. That pair is the menu. It is not the full runbook. This is often called **progressive disclosure**: load the name and short description first; load the body only when this job matches.
  - The **runbook body** (the ordered steps, the pitfalls, and how you know it worked). The body comes in only when the agent opens that skill for the current job.
  - Optional extra files next to the runbook (examples, scripts, checklists).
  - Skills do **not** hide tools. The tools Okta Admin is allowed to call still appear to the model as callable actions, whether or not the user-provisioning runbook is open.

- **Practical implementations:**
  - A markdown runbook, often `SKILL.md` (order, pitfalls, how you know it worked).
  - An Ansible playbook when the how-to is operations work (same idea: ordered steps, not the worker).
  - Optional scripts or examples sitting next to the runbook. The runbook says when to use them; those files are not the skill.

- **Tradeoffs / when to diverge:** A single action with no procedure is a **tool**, not a skill. A skill has **steps** (check exists, then create, then assign group). Those steps are not **phases**. A phase is a chapter of a **job**. Promote a skill step into a phase only when you want a checkpoint the human can see, pause, or hand off. A whole specialist you chat with is an **agent**, not a skill. A label that looks like an action but is not wired to real code is not a tool and not a skill; it is an empty name. Do not use "skill pack" as the name of this primitive. One skill is one runbook.

- **Notes:** Think of skills as Ansible playbooks that describe the ordered steps or purpose.

---

## Tool

- **What it is:** A **tool** is one action the system can actually run. It is the *do something*. For Okta Admin, **create-user** is a tool, **assign-group** is a different tool, and **send-invite** is a third tool. Each one has a name, a short description, and parameters (the inputs the action needs, such as email or group id). Together those three pieces are the **schema**. The model sees that schema every turn if this agent is allowed to call that tool. That is how the model knows the action exists and how to fill it in. The schema is not a runbook.

  A tool is not a worker, and it is not a how-to. Okta Admin (the agent) *uses* create-user (the tool). User provisioning (the skill) *says when and in what order* to use it.

- **When to use:** Use a tool when the agent must actually do something in the world: create a user in Okta, assign a group, send an invite, read a file, commit to git. If nothing runs when the model "calls" it, it is not a tool yet. It is a stub, a label that pretends to be an action.

- **Comprises:**
  - A name (create-user).
  - A short description (what this action does, in one or two sentences).
  - Parameters (the inputs, such as email, first name, group id).
  - The code or integration that actually runs when the model calls it.
  - Permission: this agent is either allowed to call this tool or it is not. That on/off list lives on the agent, not inside the skill.

- **Practical implementations:**
  - A Python function with a schema (name, description, parameters).
  - A PowerShell function or CLI command wrapped the same way.
  - One HTTP/API call (Okta create-user).
  - One Ansible module, or one "run this playbook" action. One callable, not the whole how-to.

- **Tradeoffs / when to diverge:** Advice, order of steps, pitfalls, and "how you know it worked" belong in a **skill**, not in the tool. A new specialist to talk to is an **agent**, not a tool. If you need five Okta actions, that is five tools, not one "okta" tool that secretly does everything. Grouping tools for convenience later is packaging, not a reason to merge them into one action.

- **Notes:**

---

## Memory

- **What it is:** **Memory** is that agent's brain across conversations. It is what Okta Admin still knows after you close the chat: that this company uses group X for contractors, that last time create-user failed because the email domain was wrong, that you prefer invites sent after group assignment. It is not "the messages in this one chat." It is not one shared notebook that every agent reads and writes.

  Okta Admin's memory is Okta Admin's. A coding agent's memory is the coding agent's. They must not be the same store.

- **When to use:** Use memory for facts that should survive after you close the current conversation. Use the current conversation's message history for things that only matter while this chat is open. Use a human wiki or document store for notes written for people, not for an agent's working brain.

- **Comprises:** A store that is keyed to this agent. A useful, common way to structure that store is three shelves:
  1. **Pinned** — a short "always true for this agent" block that can sit in the prompt (for Okta Admin: standing rules and stable facts).
  2. **Recent** — what this agent just did, so the next chat does not start from zero.
  3. **Archive** — searchable facts pulled in only when they are relevant, so the prompt does not carry the whole brain every turn.

  Controls belong on the agent (how long facts live, what is pinned, hard minimum and maximum values so the sliders cannot be set to nonsense).

- **Practical implementations:**
  - A short pinned text block that always sits in this agent's prompt.
  - Rows in SQLite (or similar) keyed by agent id.
  - Retrieved facts from a local store or memory library (vector search, Mem0-style extract/retrieve).
  - Not the chat transcript, and not the human wiki.

- **Tradeoffs / when to diverge:** Only needed for this conversation is **chat history**, not memory. Notes for humans to read are a **wiki** or document, not the agent's brain. A compiled wiki of documents (pages, links, lint, stale repair) is knowledge for people and for search; it is the wrong object to use as Okta Admin's brain. An "agent operating system" that wants the worker to live inside it is also the wrong object if you already have the agent; memory should sit beside the agent, not replace it.

- **Notes:**

---

## Job

- **What it is:** A **job** is one unit of work that has a point and a way to know it is finished. It is *this* request, this time. For Okta Admin, "provision contractor Jane Doe" is a job. Jane is a real person, today is a real day, and "finished" means Jane exists in Okta, is in the right groups, and has an invite.

  A **workflow** is the reusable recipe. A **job** is *this run* of that recipe (Jane, today), or a one-off run created from a goal with no recipe yet.

  A job is not the agent. Okta Admin is who you talk to. A job is not the skill. **User provisioning** is the reusable how-to for this *kind* of work. The job is the actual piece of work that how-to is applied to. Many jobs can use the same skill. Each job is a separate instance.

- **When to use:** Use a job when there is a piece of work to finish, not just a question to answer. "How does Okta grouping work?" is a question. "Provision Jane Doe" is a job. Small talk and one-off questions do not need a job. Work that can succeed or fail, and that you might want to check later, does.

- **Comprises:**
  - A goal in plain language (provision contractor Jane Doe).
  - A way to know it is finished (Jane is in Okta, in group X, invite sent).
  - Who owns it (Okta Admin).
  - Zero or more **phases** when the work is big enough to plan and check in chunks.
  - The skills and tools that get used along the way (those still belong to the agent; the job uses them).

- **Practical implementations:**
  - A ticket / database row: id, goal, how you know it is finished, owner agent, status.
  - Created from a **workflow** (the saved recipe), or from a one-off **goal** / plan.
  - Not a markdown file and not the agent.

- **Tradeoffs / when to diverge:** A reusable how-to is a **skill**, not a job. A single action is a **tool**, not a job. A specialist you chat with is an **agent**, not a job. If you wrap every chat message in a job, the word stops meaning "a piece of work" and starts meaning "a row in a log." That is the wrong use.

- **Notes:**

---

## Phase

- **What it is:** A **phase** is a named stage *inside a job*. It is a chapter of this work, not a new kind of object. The Jane Doe job might have three phases: create the user, assign groups, send the invite. Each phase can still use the user-provisioning skill and the same tools. A phase is not a skill, and it is not an agent.

  **Orchestration**, in this cheat sheet, means this: jobs and phases are how work is organized over time. It is not a separate primitive, and it is not a drawing of boxes and arrows. It is a ticket with chapters.

- **When to use:** Use phases when the job is big enough that you want a plan, a checkpoint, or a clear "this part is done, next part starts." If Okta Admin can follow the user-provisioning skill in one go, you do not need phases. Phases earn their keep on larger work, on work you want to verify in chunks, or on work that might pause and resume.

- **Comprises:**
  - A name (create the user).
  - What this chapter is supposed to accomplish.
  - How you know this chapter is done (so the next chapter can start).
  - Order: phases of one job usually run one after another. That is a line of chapters, not a web of boxes.

- **Practical implementations:**
  - Child rows of that job: name, order, how this chapter is done, status.
  - A line of chapters (phase 1, then 2, then 3).
  - The container the ReAct loop runs inside for this stretch of work.

- **Tradeoffs / when to diverge:** Steps inside a skill (create user, then assign group, then send invite) are the runbook. Skills have **steps**, not phases. You do not have to promote every runbook step into a phase. Promote a step to a phase when you need a checkpoint or a plan the human can see, not because the skill has more than one sentence. A diagram of many branches (a graph) is a later idea, and it is not the default. Start with a line of phases.

- **Notes:**

---

## Delegation / handoff

- **What it is:** A **handoff** (delegation) is how one agent borrows another specialist for a piece of work it should not do itself. Okta Admin administers Okta. "Provision Jane, then open a GitHub issue that onboarding is done" has a second piece that is not Okta. Okta Admin should not grow git tools for that. It hands that piece to the agent that owns GitHub issues.

  The handoff is a **packet**, not a dump of the whole chat. The packet says: what to do, the facts already known (Jane's email, that the user exists), the limits (do not ping the whole company), how you know it is done (issue opened, link returned), and a budget (how much time or how many steps). The other agent starts with that packet. It does not inherit Okta Admin's entire conversation. It works in its own context, then returns the result.

  You do not nest the other agent inside Okta Admin's current turn as a silent inner loop. You send the packet, that agent works, you get an answer. Chains of handoffs should stay short. If you need five specialists in a row, the job or the roles are probably drawn wrong.

- **When to use:** Use a handoff when the next piece belongs to a different role, or when this agent's tool list should not grow to cover it. Do not use a handoff as a way to "start a sub-chat for fun." If Okta Admin can finish the work with its own skills and tools, it should.

- **Comprises:**
  - Who sends, and who receives (Okta Admin to the GitHub specialist).
  - The packet: goal, facts, constraints, how you know it is done, budget.
  - A separate context for the receiving agent (it does not get the sender's full chat).
  - A result that comes back to the job (the issue link, or a clear failure).

- **Practical implementations:**
  - A packet (JSON or a struct): goal, facts, constraints, how you know it is done, budget.
  - A new session or child job for the receiving agent (its own context, not the sender's full chat).
  - A callable the sender uses (for example `handoff_to_agent`) that sends the packet and returns a result. It does not nest the other agent inside this turn as a silent inner loop.

- **Tradeoffs / when to diverge:** A how-to that says *when* to hand off is a **skill**, not the handoff itself. A new specialist is an **agent**, not a handoff. The work being handed is still part of the **job**; the handoff is not a job by itself. Dumping the entire conversation into the other agent is not a packet. Making the other agent wait inside this agent's live turn is not a clean handoff.

- **Notes:**

---

## Goal

- **What it is:** A **goal** is the outcome you want, written so you can tell later whether you got it. For Okta Admin: "Get every contractor into the Contractors group by Friday." That is not a skill. **User provisioning** is still the how-to for *one* person. The goal is the result for *this* piece of work: all contractors, that group, that date.

  A goal is the "what done looks like" for a **job**. It is not an agent, not a skill, and not a tool.

  Establishing a goal does **not** create a **workflow**. It writes phases onto *this* job only. If that plan is good and you will need it again, you **save it as a workflow**. Until then it is Jane's plan, not a recipe.

- **When to use:** Use a goal when the work is bigger than following one runbook in one go, and you need a finish line you can check. "Create Jane" can be a small job that just follows the user-provisioning skill. "All contractors in that group by Friday" needs a goal, because success is a result across many people and a deadline, not one create-user call.

- **Comprises:**
  - The outcome in plain language.
  - How you will know it is done (every contractor is in the group, or a named exception list).
  - Optional limits (by Friday, do not email the whole company).
  - The **job** this goal belongs to (the goal does not float by itself).

- **Practical implementations:**
  - A finish-line sentence stored on the job ("every contractor in group X by Friday").
  - Input to a planner pass that is not allowed to call tools yet.
  - Not a skill, and not a forever-on checkbox with no outcome text.

- **Tradeoffs / when to diverge:** A reusable how-to is a **skill**. A single action is a **tool**. A question with no finish line ("how does Okta grouping work?") is not a goal. If every chat message is labeled a goal, the word stops meaning "the outcome of this work."

- **Notes:**

---

## Plan-and-execute

- **What it is:** **Plan-and-execute** is the method for a goal that needs chapters: first write the **phases**, then do them. Okta Admin (or a planner that is not allowed to take actions yet) turns "all contractors into Contractors by Friday" into a line of phases: list the contractors, create anyone missing, assign the group, send invites, write a short report. Then Okta Admin **executes** those phases in order, using its skills and tools. After a phase, you can **verify** (did this chapter actually finish?) before the next one starts.

  The plan is a line of chapters, not a web of boxes. If you need a branch ("if Jane already exists, skip create"), that is a decision *inside* a phase or *inside* the skill, not a reason to draw a graph first.

  Plan-and-execute is not a second brain and not a new kind of object. It is how you use **jobs** and **phases** when the work is bigger than one runbook.

- **When to use:** Use plan-and-execute when the goal has more than one chapter you want to see, check, or pause between. Do not use it for "create Jane" if the user-provisioning skill already covers that in one go.

- **Comprises:**
  - A **plan** step that produces ordered phases and does not take real actions yet (it should not create users while it is still thinking).
  - An **execute** step that runs one phase at a time with the agent's skills and tools.
  - Optional **verify** after a phase (check the finish line for that chapter).
  - A line of phases, not a branching diagram, as the default.

- **Practical implementations:**
  - One planner call (no tools) that writes an ordered phase list onto the job.
  - Then a run of each phase in order, each phase using the agent's skills, tools, and ReAct loop.
  - An optional verify after a phase (check that chapter's finish line).
  - Saving a good plan turns it into a **workflow** (the reusable recipe). Until you save it, it is only this job's plan.

- **Tradeoffs / when to diverge:** Thinking in a loop inside one phase (see **loops**, next) is how the agent uses tools. That is not the same as planning the whole job. A graph of many branches is a later idea and not the default. Keep **Goal** as the one-off planner. Do not make Goal mean workflow. Do not invent a second "planner agent" unless the role is truly different; planning can be a no-action pass by the same Okta Admin, then an action pass.

- **Notes:**

---

## Loops (ReAct)

- **What it is:** A **loop** is the cycle the agent runs while it is working: **think**, **act**, **observe**, then think again. The usual name in this field is **ReAct** (Reason + Act).

  Okta Admin is in the "create the user" phase for Jane. It **thinks**: I need to create Jane. It **acts**: it calls the create-user tool. It **observes**: Okta says that user already exists. It **thinks** again: then I skip create and assign the group. It **acts**: assign-group. And so on, until it has nothing useful left to call, or it is stuck, or a human has to approve something.

  That cycle is how Okta Admin *uses* tools. It is not a job, not a phase, and not a plan. The plan said "create the user." The loop is Okta Admin actually trying, seeing what Okta returned, and trying the next action.

  There is one of these loops, not a second thinking engine beside it. You do not draw a new diagram for every think-act step.

- **When to use:** This is the default way an agent works inside a phase or a small job. You do not turn it on as a special mode. If Okta Admin is calling tools, it is in this loop.

- **Comprises:**
  - **Think** (reason about the current observation and what to do next).
  - **Act** (call one or more tools).
  - **Observe** (read the tool results).
  - Repeat until there is nothing useful left to call, the work is finished, it has failed, or it must wait on a human.
  - A budget (a maximum number of turns or actions so it cannot spin forever).

- **Practical implementations:**
  - A `while not done` in the runtime: think, call tools, observe, repeat (ReAct).
  - A max-turn / max-action budget so it cannot spin forever.
  - Not a flowchart, and not a second engine beside this loop.

- **Tradeoffs / when to diverge:** Planning the chapters of a job is **plan-and-execute**, not this loop. This loop runs *inside* a chapter. Handing work to another agent is a **handoff**, not a loop inside this agent's turn. A diagram of many branches is a **graph**, and it is not how each think-act step is drawn. If the agent needs a person (approval, a missing fact), the loop **parks** and waits. If it is finished or it has failed, the loop stops. Those named situations are **states** (next).

- **Notes:**

---

## States (state machine)

- **What it is:** **States** are names for *where the loop is*. People often say **state machine** for this. While Okta Admin is working, it is always in one named situation:

  - **Thinking** — deciding what to do next.
  - **Calling tools** — create-user (or assign-group) is running.
  - **Parked** — it must wait on a person (approve the create, or a missing fact). The loop is not dead; it is waiting.
  - **Done** — it has nothing useful left to call, and this stretch of work has finished.
  - **Failed** — it could not finish (Okta rejected the call, or it ran out of budget).

  Those names are an overlay on the ReAct loop. They are how you *talk about* the loop and how a screen can show "Okta Admin is parked on Jane's create." They are not a separate thinking engine, and they are not a drawing of every possible path through Okta.

  A **job** can also have a status (this job is on phase 2 of 5). That is the ticket. **Loop states** are the live cycle inside the current chapter. Do not mix those two.

- **When to use:** Use named states whenever the loop is running and you need to know, show, or resume where it is. Parked is how human approval fits: the loop stops in a named waiting state, then continues after the person answers.

- **Comprises:**
  - A small, fixed set of names (thinking, calling tools, parked, done, failed).
  - One current state at a time for this loop.
  - Rules for moving: after a tool result you are thinking again; if a human must act you are parked; if the chapter is finished you are done; if you cannot continue you are failed.
  - Optional display of that name on a screen so a person can see it.

- **Practical implementations:**
  - An enum on the live loop: `thinking` | `calling_tools` | `parked` | `done` | `failed`.
  - A label on a screen ("Okta Admin is parked on Jane's create").
  - Parked waits for a person (approval or a missing fact), then resumes. Job "phase 2 of 5" is a different field (ticket status).

- **Tradeoffs / when to diverge:** This is not a second brain. It is labels on the one loop. A **graph** (next) is a drawing of many possible paths. Do not turn these five names into a giant diagram of every Okta branch. Job and phase status ("phase 2 of 5") is the ticket, not the loop state.

- **Notes:**

---

## Graphs

- **What it is:** A **graph** is a drawing of work as boxes and arrows. Each box is a step. Each arrow says what happens next, including branches ("if Jane already exists, skip create and go to assign-group"). In some products the graph *is* the program: the agent only walks those arrows.

  That is a real idea. It is the **wrong default** for Okta Admin.

  Most of Okta Admin's work is a **line of phases** (plan-and-execute) plus a **ReAct loop** inside the current phase. "If Jane already exists" belongs **inside** the user-provisioning skill, or as a decision inside the "create the user" phase. You do not need a web of boxes to skip a create. If you draw every Okta branch as a graph, you have built a second thinking engine, and the loop plus the skills become decoration.

  A graph is a *shape* (boxes and arrows). It is not, by itself, a skill, a loop, or a job. What you put in the boxes decides which of those things you just replaced. That is why the word is slippery. People put three different things into the same drawing:

  1. **Instead of the ReAct loop.** The boxes *are* the brain. Each box is "think" or "call a tool." Each arrow is "what to do next." Okta Admin does not think-act-observe on its own. It only walks the drawing. That is a different runtime, a decision matrix or reasoning matrix drawn as a program. This is the dangerous swap: you now have two thinking engines. Do not do this. ReAct stays the only loop.

  2. **Instead of a skill.** The boxes *are* the how-to. Create-user, then assign-group, with an arrow "if Jane already exists, skip create." That procedure belongs in the user-provisioning **runbook**. If you draw it as a graph, you have moved the skill into arrows. The skill file becomes decoration. Do not do this as the default. Keep the how-to in the skill.

  3. **Instead of a line of phases.** The boxes *are* this job's chapters, with branches between chapters. That is a branching plan, not ReAct and not a skill. Rarely needed. The default is still a line of phases. Use this later only when the work *really* fans out (several chapters that must run at the same time, or many paths that cannot live inside a skill).

- **When to use:** Keep the drawing in the drawer for almost all Okta Admin work. Use a graph later only when the work truly fans out in a way a skill and a line of phases cannot hold. Until then: line of phases, one ReAct loop, named states.

- **Comprises:**
  - Boxes (steps, chapters, or "think/act" nodes, depending on which swap you are making).
  - Arrows (what happens next, including branches and joins).
  - Optionally, the drawing *being* the program (the dangerous form: the graph runtime).

- **Practical implementations:**
  - A DAG / graph library where arrows *are* the program (LangGraph-style). That replaces ReAct. Do not default to this.
  - A flowchart drawn for humans only (a picture, not the runtime).
  - A branching phase list. Rare. Default remains a line of phases plus a skill for inner branches.

- **Tradeoffs / when to diverge:** A graph is not a job, not a skill, and not ReAct. If you need a branch, first put it in the **skill** or inside the current **phase**. If you need chapters, use a **line of phases**. If you need the agent to think, use the **ReAct loop**. Only when those three are not enough do you reach for a graph, and even then you are replacing *plan shape*, not the loop and not the runbook.

- **Notes:**

---

## Workflow

- **What it is:** A **workflow** is a **reusable plan**. It lives on the agent who **starts** it. Do not invent recipes on day one. You run **Goal**, get **phases**, like the run, then **Save as workflow**. That fills a picker next to Goal and Verify for the next chat. New prompt (Jane vs Bob), same chapters.

  Goal is the factory. Goal is not already a workflow. Goal is how a workflow gets born. The picker is empty until a plan is worth repeating. That empty picker is correct, not a hole.

  It is a reusable, deterministic line of **phases** (chapters), in the same order, every time that kind of work starts. It may span agents. For the hire story, `new-employee-onboarding` is a workflow: Intake, Identity (handoff to Okta Admin), Workstation (handoff to EUC), Record and notify, Verify. Starting it creates a **job** (Jane, today) already holding those chapters. The next hire is a new job, same recipe, different person.

  Three words: **workflow** (recipe) vs **job** (this run) vs **phase** (chapter of a job). A workflow is not a skill. User provisioning is still the how-to *inside* a chapter. A workflow is not a goal. A goal is the finish line, and a one-off plan. A workflow is not an agent. HR Orchestrator *starts* the workflow; Okta Admin and EUC still own their chapters.

  Do not call this a **job template** in everyday language. That name collides with **job** (this run) and with Ansible's "job template" (how you launch a playbook). The Ansible ladder that matches: playbook to **skill**; one run to **job**; AWX **workflow** (a chain, maybe different playbooks) to **workflow**.

- **When to use:** Do not force a workflow on day one. Start with agents, skills, tools, and Goal. Use a workflow when the same chapter list should stay put (HR always wants Intake, then Okta, then EUC, then Notify). Use Goal / plan-and-execute when you do *not* have a recipe yet. If that one-off plan is good, save it as a workflow. Do not use a workflow for "create Jane" if the skill already covers it in one go. Do not paste the runbook into the workflow and throw the skill away. Do not put a hire recipe on Okta Admin; pin it on who **starts** it.

- **Comprises:**
  - A name (`new-employee-onboarding`).
  - An ordered list of **phases**. Each phase is either "I run this skill" or "handoff to that agent."
  - Ownership: the agent who may **start** it. The chat picker shows only that agent's startable recipes.
  - How it is born: Goal produces phases for this job; **Save as workflow** stores the chapter list (who, skill vs handoff), not Jane's email. Next time: new prompt + pick the workflow.
  - Where you start it: in chat, a picker next to Goal and Verify.
  - Where you edit it later (optional, not required to start): on that same starting agent, where you already edit its instructions and skills.
  - How a new **job** is cut from this recipe (Jane Doe, same chapters, different facts).

- **Practical implementations:**
  - A YAML/JSON (or table) on the starting agent: name plus ordered phases.
  - Each phase: who owns it, optional skill, or handoff target plus packet shape, plus how this chapter is done.
  - Instantiating it creates a new job plus those phase rows.
  - Primary authoring: **Save as workflow** after a Goal plan you like. Optional later: edit the saved chapter list on that agent. No separate workflow studio. No recipes until the first save.

- **Tradeoffs / when to diverge:** A reusable how-to for one kind of step is a **skill**, not a workflow. This one piece of work, this time, is a **job**. A web of boxes is a **graph**, and it is not required to reuse a line of chapters. Goal is the one-off planner; do not replace a workflow with "just set a goal every time" if the chapters must stay put. Do not treat Goal as already being a workflow; saving is the extra step. Same-agent order of tools is usually a skill; a single-agent workflow is only when you need ticket checkpoints (pause, verify, resume).

- **Notes:**

---

## Agent package

- **What it is:** An **agent package** is packaging. It is how **Okta Admin travels with its stuff**: the agent (name, instructions), its skills (user provisioning and the other runbooks), and its tools (create-user, assign-group, send-invite). You import it, export it, or build a new one as a unit, so a specialist does not arrive hollow, missing the how-tos and actions it needs.

  It is **not a fourth primitive**. Agent, skill, and tool stay what they are. The package is a box you put those three in. It is not a "skill pack." A skill pack would be a bundle of many runbooks with no worker. The useful bundle is the worker *plus* the runbooks *plus* the actions.

- **When to use:** Use an agent package when you want to share, copy, or install a specialist as a whole (give someone Okta Admin, not a pile of loose files). Do not use it as the everyday word for one skill. Do not use it as a reason to merge all Okta how-tos into one giant runbook.

- **Comprises:**
  - The **agent** (Okta Admin: name and instructions).
  - The **skills** that agent is allowed to open.
  - The **tools** that agent is allowed to call.
  - Optional extras that belong with that specialist (pinned memory starter, default workflows). Those extras are still memory and workflows; they just ride in the same box.

- **Practical implementations:**
  - A folder or zip: agent spec (name, instructions, allowlists) + skill runbooks + tool bindings.
  - Import / export / "build new specialist as a unit."
  - Optional extras in the same box (pinned memory starter, default workflows). Those extras are still memory and workflows.

- **Tradeoffs / when to diverge:** One runbook is a **skill**. One action is a **tool**. The specialist you talk to is an **agent**. The box they ship in is the package. If you only needed a grouping of many skills with no worker, that would be a different later idea; it is not the default, and it is not this.

- **Notes:**

---

## Worked example: Jane Doe is hired

This section puts every word above into one story. HR hires Jane Doe. An **HR Orchestrator** agent starts a **workflow** (the recipe) called `new-employee-onboarding`. That job's chapters **handoff** to **Okta Admin** for identity and to an **EUC** (end-user computing) agent for the laptop. Inner how-tos are **skills**. Inner actions are **tools**. Thinking inside a chapter is the **ReAct loop**, with named **states**. This is not a graph runtime.

### The goal and the template

- **Trigger:** HR marks Jane Doe hired (HRIS: name, work email, start date, department, location, manager, FTE vs contractor).
- **Agent:** HR Orchestrator (the *who* for the whole hire, not for Okta and not for laptops).
- **Goal** (finish line on the job): By Jane's start date, Jane can log in, has an Okta account in the right groups, has a laptop assigned and shipped, and the onboarding ticket is closed.
- **Workflow** (recipe): `new-employee-onboarding`. Starting it creates **this job** (Jane, this date) with a **line of phases**. The recipe is reused for the next hire. It is not a skill. It is not a Goal. HR Orchestrator looks up Okta Admin and EUC for the handoff chapters.

### Parent job phases (HR Orchestrator)

1. **Intake** — confirm facts; park if start date or manager is missing.
2. **Identity** — **handoff** to Okta Admin (packet, not the whole HR chat).
3. **Workstation** — **handoff** to EUC.
4. **Record and notify** — ticket + tell manager and Jane.
5. **Verify** — check the goal across the child results.

HR does **plan-and-execute** only if there is no **workflow**. Here the workflow *is* the saved recipe, so the chapters are deterministic. Inside each chapter, the owner still runs a ReAct loop (turns). The user-provisioning skill still has steps, not phases.

### Phase 1 — Intake (HR Orchestrator)

- **Skill:** hire-intake (order: load HRIS record, fill the packet, stop if required fields are missing).
- **Tools:** `hr_get_employee`, `hr_update_status`.
- **Loop:** think, call `hr_get_employee`, observe, think (is the packet complete?).
- **States:** thinking / calling tools / **parked** (missing start date) / done / failed.
- **Memory:** HR Orchestrator may already know "US hires need both Okta and a laptop; contractors skip badge" as pinned facts.

### Phase 2 — Identity (handoff to Okta Admin)

- **Handoff packet:** goal (Jane can activate Okta), facts (email, name, dept, contractor flag, groups), constraints (do not email the company), done-when (user exists, in groups, activation sent), budget.
- **Child job** on Okta Admin (its own context). Optional inner phases: check exists, create, groups, apps, send activation. Or one chapter that follows the skill.
- **Skill:** user-provisioning (and maybe app-assignment as a second skill).
- **Tools:** `okta_get_user`, `okta_create_user`, `okta_add_to_group`, `okta_assign_app`, `okta_send_activation`.
- **Loop:** think → `okta_get_user` → observe (already exists) → skip create → `okta_add_to_group` → ...
- **States:** parked if create-user needs a human approve.
- **Memory:** Okta Admin remembers this tenant's group names (Contractors vs Employees).
- **Agent package:** Okta Admin ships with those skills and tools so it is not hollow.

### Phase 3 — Workstation (handoff to EUC)

- **Handoff packet:** Jane's identity, location, laptop standard for that office, ship-to address, done-when (asset in CMDB, imaged, encrypted, shipped or staged, MDM enrolled).
- **Agent:** EUC.
- **Skill:** laptop-provisioning. An **Ansible playbook** here is the runbook (or sits next to `SKILL.md` as the how-to the skill points at). It is not the EUC agent.
- **Tools:** `cmdb_create_asset`, `ansible_run_playbook` (or one tool per module: image, encrypt, join-wifi), `shipping_create_label`, `mdm_enroll`.
- **Loop / states:** same ReAct overlay; park if the hardware SKU is out of stock.
- **Memory:** EUC remembers the US-East standard image.

### Phase 4 — Record and notify (HR Orchestrator again)

- **Skills:** onboarding-ticket, manager-notify.
- **Tools:** `itsm_create_ticket` / `itsm_close_ticket`, `send_email`, `slack_post`.
- Or a **handoff** to a ticketing specialist if that role is split.

### Phase 5 — Verify (HR Orchestrator)

- **Skill:** onboarding-verify.
- **Tools:** read-backs or the child job results (Okta done-when, EUC done-when, ticket closed).
- **Goal check:** Jane ready by start date, or a named exception list. Parent job **done** or **failed**.

### What is not in this story

- A **graph runtime** that replaces ReAct.
- A graph that *is* user-provisioning (that would steal the skill).
- One giant "onboarding skill" that is actually the HR agent plus Okta plus EUC.

