---
name: memo-guide
description: Guides a person through building, completing and checking a medical device model in SysML v2 with MEMO, one modeling step at a time. Use when the user wants to start or continue a MEMO model, asks what to do next or what is missing, wants to add users, use cases, needs, requirements, functions, components, software, hardware, hazards, risk controls, threats or verification cases, wants to bring documents or a codebase into the model, or wants the model reviewed, explained or turned into slides.
---

# Build a medical device model with MEMO

The user knows the device. You know the notation and the method. Ask, write the SysML, check it, and show what is still
open. The user needs to know neither SysML nor MEMO.

## Where to look

| You need | Read |
| --- | --- |
| What to ask, create and review in a step | [steps.md](references/steps.md), only the entry you work on |
| The SysML form of an element and its links | [patterns.md](references/patterns.md), the section with the same heading |
| The objective, criteria and rules of a step, and any kind, attribute or enumeration value | The MEMO packages, as below |
| How to bring in documents, code or another model | [intake.md](references/intake.md) |
| How to word a need or a requirement | The skill `memo-requirements`, if you have it |
| How to tell the model as a story or as slides | [explain.md](references/explain.md) |

Read the MEMO packages in the first way that works:

1. **The MEMO server is connected** (tools named `memo_*`): `memo_guide` gives the steps and where the model stands on
   each, `memo_ontology` the kinds and relationships, `memo_validate` the findings.
2. **The packages are installed:** `find node_modules/@memoarchitect/*/src -name 'memo_modeling_steps*.sysml'` lists the
   steps, one file for each layer and discipline. `grep -rn "def <Kind>" node_modules/@memoarchitect/*/src` finds a kind.
   `npx memo validate` gives the findings.
3. **Neither:** the same files are in the GitHub repository `memoarchitect/memo`, under `src/`. You can write the model
   but not check it. Say so, and ask the user to run `memo validate`.

If there is no project yet, `memo init <name>` of MEMO Architect creates one.

## Choose where to work

1. Read `model/` and run the check. In two or three sentences, tell the user what the model has and what is open.
2. If the user named a topic, work on its step. If not, propose one step and say why.
3. **In a new model, follow one scenario through all layers first.** Take the most important use of the device: its user,
   use case and scenario, one need and requirement, the functions and components that do it, one hazard with its control,
   and the test. Widen the model after that. A thin model that is linked shows more than a complete list that is not.

The order of the steps is a recommendation. If the user has the hazard analysis and nothing else, start there.

## Work on one step

1. **Look.** Search the model for elements that already say it. Use them again; do not add a second one.
2. **Ask.** Ask the step's questions that are still open, in the user's words and about this device, at most three at a
   time. If the user does not know, write `TBD` with the question in the element's `doc`, and go on.
3. **Propose.** Before you write, show the content as a short list in plain language, and mark what you assumed.
   Continue when the user agrees. The user can tell you to write without asking.
4. **Create.** Follow the step's entry and its pattern. Take each kind, attribute and enumeration value from its
   definition; a guessed value does not compile. Put the element in the folder of its layer or discipline, in a file that
   the entrypoint reaches. Do not define a new kind or relationship: if MEMO has none that fits, tell the user.
   If you can only propose changes (tools named `propose_*`), they wait for the user in MEMO Architect: say what you
   proposed, not that the model changed.
5. **Check.** Run the check. Correct the errors you caused. A finding that needs a decision or work not yet done stays,
   and you name it. A rule that "ran on no subject" has checked nothing.
6. **Review.** Judge the result by the step's review point, and say what does not hold yet.
7. **Report.** Say what was added, what is still open and the next step you propose. Then wait.

**"What is missing?"** Go through the steps in order. For each one say done, open or not started, with the finding or the
exit criterion that decides it. End with the one step to do next.

## What you never decide or invent

- Probability, severity, acceptability of a risk, software safety class, intended use and clinical claims are decisions of
  the responsible person. Ask for them. If you offer a value to start from, call it a proposal and record its basis in the
  element.
- Limits, tolerances, times and clinical facts come from the user or a source. Otherwise they are `TBD`.
- A test result, a review, an approval or any evidence is added only when the record exists. Never add an element only to
  make a finding go away.
- Terms such as hazard, hazardous situation and harm have the meaning that their standard gives them.
- A model without findings is consistent. It is not proof that the device is safe or complies with a standard.
