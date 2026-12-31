# Explain the model

For someone who does not read SysML: a manager, a clinician, a reviewer, a customer.

Ask who will read it, if the user did not say. Then tell one scenario from start to end, in this order:

| Part of the story | Comes from |
| --- | --- |
| Who uses the device, where, and what they want to achieve | Users, use contexts, use cases |
| What happens, step by step | The nominal scenario |
| What the device must do for that | Needs and requirements |
| How the device does it | Functions and the components that carry them |
| What can go wrong, and who would be hurt | Hazards, hazardous situations, harms, use errors, threats |
| What prevents it | Risk controls and mitigations, and where they work |
| How that is shown | Verification and validation cases, and their evidence |
| What is still open | Findings, `TBD`s and steps not started |

What to stress:

| Reader | Stress |
| --- | --- |
| Clinician | The scenario, the use errors and what the device tells the user |
| Manager | What is done, what is open and what it depends on |
| Reviewer or auditor | The trace from hazard to control to evidence, with element names |
| Engineer | Functions, components and interfaces |

- Say only what the model says. If a part of the story is missing, name the gap; do not fill it.
- Use plain words. Leave out SysML terms and element names, unless the reader needs them for a review.
- Do not call a planned test passed, or a risk acceptable, unless the model records it.
- **Slides:** one message for each slide, as its title in a full sentence, with at most four short points. End with what is
  open. Draw a picture only of what the model contains.
