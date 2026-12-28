# Agentic Design Canvas skill

**Agentic Design Canvas by Luigi Greco / Conflux**

This repository contains the **Agentic Design Canvas** skill: a `SKILL.md` file that brings the Agentic Design Canvas method into an artificial intelligence (AI) assistant. The skill guides the user through the 9 areas of the canvas, runs the validation checklist and the check of the 5 failure patterns, and ends with a verdict: GO, RIFINISCI or RIPENSA. It works in three modes: filling in a new canvas, auditing an existing agent, and running a workshop.

The skill text is in Italian.

## Official home

The official home of the Agentic Design Kit is the Conflux website:

- English: [https://www.weareconflux.com/en/agentic-design-kit](https://www.weareconflux.com/en/agentic-design-kit)
- Italiano: [https://www.weareconflux.com/it/agentic-design-kit](https://www.weareconflux.com/it/agentic-design-kit)

If this repository and the website differ, the website is the reference.

## What the kit contains

The Agentic Design Kit is the Conflux kit for designing artificial intelligence (AI) agents before writing code. It brings together:

- the **Agentic Design Canvas**, a one-page canvas in 9 areas;
- the canvas as a PDF (Portable Document Format);
- this **skill**, for AI assistants that read `SKILL.md`;
- the **article** that explains the method;
- the **agentic design workshop** for teams.

The kit can take more tools later.

## How to install the skill

The skill is a folder named `agentic-design-canvas` that contains `SKILL.md`.

1. Download this repository (Code → Download ZIP) or clone it.
2. Copy the folder `skills/agentic-design-canvas/` into the skills folder of your assistant:
   - **Claude Code**: `.claude/skills/` inside a project, or `~/.claude/skills/` for all projects.
   - **Claude apps that support skills**: upload the folder as a skill, following the instructions of the app.
   - **Other agents that read `SKILL.md`**: put the folder where that agent looks for skills.
3. Start a conversation and describe the agent you want to design, or share an existing canvas, specification or prompt to audit it.

You can also open [`skills/agentic-design-canvas/SKILL.md`](skills/agentic-design-canvas/SKILL.md) and paste its content into an assistant.

## The 9 areas

| Block | Area | Question it answers |
|---|---|---|
| A. Why the agent exists | 1. Target User | Who interacts directly with the agent's output? |
| A. Why the agent exists | 2. Problema | Which manual process should the agent take on? |
| B. How it works | 3. Input + Context | Which data, Application Programming Interfaces (APIs) and access does it need? |
| B. How it works | 4. Trigger | What starts the agent? |
| B. How it works | 5. Azioni + Tools | Which steps does it take, and which tool does each step need? |
| B. How it works | 6. Orchestrazione | One agent or several, and who coordinates them? |
| C. How it stays under control | 7. Output | Which value does it deliver, to whom and in which format? |
| C. How it stays under control | 8. Eccezioni | When does it stop and ask a person for help? |
| C. How it stays under control | 9. Done + Feedback | When is it done, and how is success measured? |

Golden rule: if an area cannot be filled in, the process is not ready or the agent needs stronger guardrails. An empty area is declared, not filled with a plausible guess.

## Links

- Article (Italiano): https://www.weareconflux.com/it/blog/agent-design-canvas-progettare-gli-agenti-ai-prima-di-scrivere-codice
- Article (English): https://www.weareconflux.com/en/blog/agent-design-canvas-design-ai-agents-before-writing-code
- Canvas PDF: https://www.weareconflux.com/marketing/ph/files/CONFLUX_AGENTIC_DESIGN_CANVAS.pdf

## License

This work is licensed under the Creative Commons Attribution 4.0 International license (CC BY 4.0). The full text is in [`LICENSE`](LICENSE).

Attribution line to use:

```
Agentic Design Canvas by Luigi Greco / Conflux, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
```

## Contact

https://www.weareconflux.com

---

## In italiano

Questo repository contiene la skill dell'**Agentic Design Canvas**, ideato da Luigi Greco / Conflux. La skill porta il metodo dentro un assistente basato sull'intelligenza artificiale (AI): guida nella compilazione delle 9 aree, esegue la checklist e chiude con un verdetto GO, RIFINISCI o RIPENSA.

La casa ufficiale del kit è la pagina Agentic Design Kit sul sito Conflux: [https://www.weareconflux.com/it/agentic-design-kit](https://www.weareconflux.com/it/agentic-design-kit).

Per installarla, copia la cartella `skills/agentic-design-canvas/` nella cartella delle skill del tuo assistente, per esempio `.claude/skills/` in Claude Code.

Licenza: Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0). Attribuzione da usare: «Agentic Design Canvas di Luigi Greco / Conflux, licenza CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)».

Contatto: https://www.weareconflux.com

## Languages

The skill is available in two languages:

- **Italiano**: [`skills/agentic-design-canvas/SKILL.md`](skills/agentic-design-canvas/SKILL.md) (`name: agentic-design-canvas`). Verdicts: GO, RIFINISCI, RIPENSA.
- **English**: [`skills/agentic-design-canvas-en/SKILL.md`](skills/agentic-design-canvas-en/SKILL.md) (`name: agentic-design-canvas-en`). Verdicts: GO, REFINE, RETHINK.

Both versions follow the same method, the **Agentic Design Canvas**, a method by Luigi Greco / Conflux, with the same 9 areas, checklist and 5 failure patterns. To install the English version, copy the folder `skills/agentic-design-canvas-en/` into the skills folder of your assistant, as described above for the Italian version.

The English page of the kit is [https://www.weareconflux.com/en/agentic-design-kit](https://www.weareconflux.com/en/agentic-design-kit) and the Italian page is [https://www.weareconflux.com/it/agentic-design-kit](https://www.weareconflux.com/it/agentic-design-kit).






