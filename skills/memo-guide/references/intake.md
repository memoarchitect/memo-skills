# Bring existing material into the model

The material can be documents, spreadsheets, a codebase, or another model. First agree on a plan, then work through it
with the steps.

1. **List what the source says**, grouped by step. Give each item its location: section, sheet and row, or `file:line`.
2. **Compare each item with the model.** Match by meaning, not only by name: read the documentation and the links of the
   element too.

   | Status | Meaning |
   | --- | --- |
   | `new` | Nothing in the model represents it |
   | `update` | An element represents it, and the source says more or something else |
   | `unchanged` | The model already says it |
   | `investigate` | Only the user can settle it: sources disagree, or the boundary or layer is unclear |

3. **Ask about structure, one question at a time**, with your recommended answer and the evidence. Where does a system end?
   Which component does a function belong to? Are two items the same element? Is the source's word the term of the
   standard? Do not ask about single values; they are `TBD` in the plan.
4. **Show the plan** as a table: status, item, kind, existing element, source. For a large source, keep it as
   `memo-intake-plan.md` at the root of the project. Change it until the user accepts it.
5. **Work through it** one step at a time, in the order of the steps. Record the source and its section in each element's
   `doc`. Report `investigate` items as open.

Do not remove an element because a source does not mention it. What code does is not evidence of what was required: a
requirement read from code is a proposal until the user confirms it.
