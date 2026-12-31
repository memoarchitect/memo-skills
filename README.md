# MEMO Skills

Skills that let an AI assistant guide you through a medical device model in [MEMO](https://github.com/memoarchitect/memo).
The assistant asks about your device, writes the SysML v2, checks it, and tells you what is still open. You need to know
your device, not SysML.

## Start with one prompt

You need no plugin. Give this to an assistant that can read GitHub, and answer its questions:

```text
Guide me through a MEMO model of my medical device. Follow skills/memo-guide/SKILL.md, and the files it refers to, in the
GitHub repository memoarchitect/memo-skills (branch main).
```

An assistant that also works in your project folder can write the files and run the check itself.

## Install

**Claude Code.** Type these two commands. The skills then start by themselves when you ask for something they cover.

```text
/plugin marketplace add memoarchitect/memo-skills
/plugin install memo@memo-skills
```

To get later changes, run `claude plugin marketplace update memo-skills` and `claude plugin update memo@memo-skills` in a
terminal.

**Other assistants.** Copy the complete folder of a skill, with its `references/`, to where your assistant reads skills.
If it has no skills, give it `SKILL.md` as an instruction file. The skills are Markdown only and need no particular tool.

They work with the MEMO 2 packages as published. Nothing in your project has to change.

## What you can ask

| Say | The assistant |
| --- | --- |
| "Guide me through the model" | Follows one scenario through all layers first, then widens the model |
| "What is missing?" | Goes through the steps and says which are done, which are open, and why |
| "Let's do the hazards" | Works on that step alone |
| "Bring this specification into the model" | Lists what is new or different, agrees the list with you, then adds it |
| "Explain the model to a clinician" | Tells it as a story, without SysML |
| "Make slides of it for management" | Makes one slide for each message, from what the model says |

## Skills

| Skill | Purpose |
| --- | --- |
| [`memo-guide`](skills/memo-guide/) | Build, complete, check and explain a model. It has the questions, what to create and what to review for each of MEMO's 43 modeling steps, and an example of the SysML for them. |
| [`memo-requirements`](skills/memo-requirements/) | Write, review and refine user needs and system, software and hardware requirements with EARS and SOPHIST. |
| [`memo-flow-walkthrough`](skills/memo-flow-walkthrough/) | Build or review one clinical, operational or functional flow, a confirmed section at a time. |

`memo-guide` replaces `memo-method-step` and `memo-model-intake`.

## What stays with you

The assistant proposes. Risk estimates and their acceptability, software safety classes, limits and clinical claims are
your decisions, and it leaves `TBD` where it has no answer. A model without findings is consistent. It does not show that
the device is safe or complies with a standard.

## Use memo-requirements

EARS and SOPHIST are built into `memo-requirements`; do not repeat them in each
request. The skill writes technical requirements in EARS form and uses SOPHIST
to check their quality before returning them.

Use the smallest useful prompt. If the assistant offers a skill picker, type
`/` (or use its equivalent), select `memo-requirements`, and write one of:

```text
Create: <need, outcome, or source reference>
Review: <requirement baseline or reference>
Refine: <requirement baseline or reference>
```

The skill inspects accessible requirements, SysML v2 models, and project context
first. It applies EARS and SOPHIST automatically, preserves baseline IDs, uses
`TBD` for non-blocking gaps, and asks only for information that prevents useful
work.

To use a SysML v2 or MEMO model as context:

```text
Refine requirement traceability and allocation using the SysML v2 model at
<model name or path> as context. Flag missing information rather than inventing
requirements.
```

Reference an available SysML v2 model by its name, path, or other
platform-specific identifier. A MEMO model is SysML v2 model context. Attach or
paste the model only when the assistant cannot otherwise access it.

In an assistant without a skill picker, invoke the installed skill by name where
supported and use the same prompt with the prefix `Use memo-requirements to`.
For example: `Use memo-requirements to refine: <requirements reference>`. If
named invocation is not available, attach the complete skill folder or provide
its contents before using the same minimal prompt.

## Hand off a review in Architect

Identify the system and the stable IDs of the viewpoints and views used in the review. In **Books**, open the intended system or subsystem and select those views in **Edit book**. Check the reader before sharing the book. A view can mention several systems, so its title or visible elements alone cannot establish membership.

## Contributing

Add a skill as `skills/<kebab-case-name>/SKILL.md`, with longer material in its `references/`. Keep it self-contained.

What a step is for and when it is done is declared in the MEMO packages. Do not repeat it here. When MEMO adds or renames
a step, update `skills/memo-guide/references/steps.md`. The blocks in `patterns.md` are together one valid model: after a
change, put them in a project and run `memo validate`.

## Credit

The idea of giving an assistant questions, creation steps and a review for each modeling step, started by one prompt, comes
from [SYSMOD](https://github.com/MBSE4U/sysmod-sysmlv2) by Tim Weilkiens. The content here is written for MEMO.
