---
name: agentic-design-canvas-en
description: "Use it to design, fill in or evaluate an AI agent before writing code with the Conflux Agentic Design Canvas: 9 areas, checklist and a GO, REFINE or RETHINK verdict. Also for audits of existing agents."
---

# Agentic Design Canvas (Conflux)

A method by Luigi Greco / Conflux to make the goals, context, delegation and limits of an agent explicit before writing code. Every decision the canvas does not make will be made by the agent in production, on assumptions that nobody has checked.

**Golden rule:** if a block cannot be filled in, the process is not ready or the agent needs stronger guardrails. Every empty block is a risk carried into production. That is why an empty block is declared, not filled with a plausible guess.

## Choose the mode

- **Filling in**: the user has an idea or a process to hand over to an agent. Follow the whole workflow.
- **Audit**: a canvas, a specification, a prompt or an agent already exists. Derive the 9 areas from the material, then move on to the checklist and the failure patterns.
- **Workshop**: the user is leading a team or a client. Provide the questions area by area and the empty grid, with no pre-filled answers.

## Workflow

1. **Check whether an agent is needed.** Sometimes it is enough to clarify a rule, change a step of the service or use a simple automation. If so, say it right away and explain why.
2. **Extract what the user has already said** and assign it to the areas. Do not ask again for information already provided.
3. **Ask only for what is missing**, one block at a time (Why, How, Control), with a few questions per turn. If the user wants an immediate draft, go ahead and mark the gaps.
4. **Fill in the 9 areas in sequence**: each area builds on the previous ones.
5. **Run the checklist and the failure pattern check.**
6. **Deliver** the canvas, the verdict, the open risks and the next actions.

Mark every non-trivial piece of content:

- `[F]` fact: stated by the user or present in the materials
- `[I]` hypothesis: your own proposal, to be validated with the people who run the process
- `[EMPTY]` missing: state who can provide the information

Do not invent timings, volumes, confidence thresholds or metrics. If you propose a starting value, mark it `[I]` and explain how to verify it.

## The 9 areas

### Block A: why the agent exists

**1. Target User**
- Who interacts directly with the agent's output? It is not the end customer, unless the end customer is the one using it.
- Current process: who does it today, how long does it take, how often?
- Who are the early adopters?

**2. Problem**
- Which manual process should be automated?
- What are the pain points, the current duration and the frequency?
- Weak signal: the problem is framed as a technology ("we need an agent that...") rather than as the friction a person experiences.

### Block B: how it works

**3. Input + Context**
- Data, APIs and access required.
- Context layer: what is always present and what changes for each task? Keeping them separate avoids both assumptions and context overload.

**4. Trigger**
- What starts the agent: an event, a time, a user request or a specific condition?
- The condition must be verifiable (for example "VIX > 25"), not generic ("when needed").

**5. Actions + Tools**
- Which steps does it take, in which order, and which tool does each step need?
- By which criterion does the agent choose one tool over another?
- Which actions are irreversible or visible outside the system? They require human approval, to be recorded under Exceptions.

**6. Orchestration**
- Single agent is the default choice. Multi-agent must be justified; more than 7 different actions is the signal to consider it.
- If multi-agent: who orchestrates? What is passed in the handoff? How is the context compressed, so that each agent receives only what its task needs?

### Block C: how it stays under control

**7. Output**
- Which value does it deliver? Describe the result, not the operations.
- Who receives it and in which format: report/document, alert/notification, action performed, updated data, other?

**8. Exceptions**
- When does it stop and ask for help: missing data, confidence below a threshold, limit exceeded, repeated error (more than 3 times), other?
- Whom does it contact and through which channel (Slack, email, system alert)?
- What happens if nobody takes charge of the case?

**9. Done + Feedback**
- The agent is done when...? An observable condition is needed.
- Success metrics set in advance: accuracy, uptime, latency. For accuracy, also clarify how it is measured and against what.
- Progress indicator and error logging: what does the user see while the agent works and when it fails?

## Validation checklist

A check scores 1 only if the canvas contains the evidence. A hypothesis `[I]` not yet validated or a decisive `[EMPTY]` scores 0, because the score must measure the maturity of the project, not the optimism of the person filling it in.

1. Repetitive process?
2. Clear rules?
3. Verifiable output?
4. Can a human correct it?
5. Tools within 7? This is a reference, not a universal threshold. Above 7, the check passes only if every tool is tied to a step and the selection criteria are verified in the context of use.
6. Feedback loop defined?

**Verdict**

- 6: **GO**
- 4-5: **REFINE**
- 0-3: **RETHINK**

If a whole area is empty, do not give GO even with 6 checks: apply the golden rule and indicate REFINE, explaining why. A GO authorizes defining the technical specifications; it does not prove that the agent is reliable or compliant with regulations.

## The 5 failure patterns

For each one, assign a low, medium or high risk, citing the canvas area that justifies it.

| Pattern | Symptom | Areas that prevent it |
|---|---|---|
| Context ambiguity | Fills the gaps with plausible assumptions or gets overloaded | Target User, Problem, Input + Context, Output, Orchestration |
| Tool overload | Too many tools, uncertain choice of actions | Actions + Tools, Orchestration |
| Lack of guardrails | Risky or irreversible actions without supervision | Exceptions |
| Infinite loops | Repeats failed attempts without stopping | Exceptions, Done + Feedback |
| Zero feedback loop | Works and fails silently | Done + Feedback |

## Delivery format

Use the user's language and keep the area names. In chat, be concise: a few lines per area. If the user asks for a document, slides or a whiteboard, use the same content in the requested format.

```
AGENTIC DESIGN CANVAS: [agent name]

+----------------------- A. WHY ------------------------+
| 1 TARGET USER                                         |
| 2 PROBLEM                                             |
+----------------------- B. HOW ------------------------+
| 3 INPUT + CONTEXT   always: ...  | per task: ...      |
| 4 TRIGGER                                             |
| 5 ACTIONS + TOOLS   1) ... [tool]  2) ... [tool]      |
| 6 ORCHESTRATION     single / multi                    |
+--------------------- C. CONTROL ----------------------+
| 7 OUTPUT            value | to whom | format          |
| 8 EXCEPTIONS        when | who | channel              |
| 9 DONE + FEEDBACK   done | metrics | log              |
+-------------------------------------------------------+

CHECKLIST: n/6 -> GO | REFINE | RETHINK
```

After the grid, report:

1. **Verdict** in one sentence, with the checks that did not pass and the reason.
2. **Main risks**: the patterns at medium or high risk.
3. **Gaps and hypotheses to validate**: what, with whom, how.
4. **Next actions**: at most 3, in order of impact on the verdict.

If the verdict is not GO, do not move on to code on your own initiative: first propose how to close the gaps. If the user wants to proceed anyway, the decision is theirs; record the open risks in the specifications.

## Quality example

Request: "I want an agent that answers customer emails".

- Weak: "Output: answers emails. Exceptions: if there are problems, notify someone."
- Good: "Output: draft reply with the source cited, delivered to the customer care operator in the ticket [I]. Exceptions: stops if the order number is missing or if the customer asks for a refund [I]; channel and owner [EMPTY: ask the customer care manager]."

The second version makes visible what still has to be decided.

## Sources

- Article: https://www.weareconflux.com/en/blog/agent-design-canvas-design-ai-agents-before-writing-code
- Canvas v1.0 (PDF): https://www.weareconflux.com/marketing/ph/files/CONFLUX_AGENT_DESIGN_CANVAS.pdf
