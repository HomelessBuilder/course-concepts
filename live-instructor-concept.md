# Live Instructor Model — Design Concept

*Status: Concept only — not in active development*
*Originated: 2026-06-30 overseer session*

## The Idea

A human-in-the-loop instruction model where a live instructor (Diego or a
trained facilitator) complements or replaces the Sabia AI instructor for
specific use cases. Kept separate from the Sabia-first design in
`~/ai-foundations-lab/` to avoid commingling.

## Potential Use Cases

- Premium tier: a student pays more for access to live instructor check-ins
  at key module milestones
- Cohort model: a group of students moves through the course together with
  a live instructor pacing them
- Enterprise/B2B: a business buying the course for their team wants a human
  facilitator
- Onboarding edge cases: students who get stuck in ways Sabia can't resolve

## Open Questions

- Does the live instructor replace Sabia or run alongside Sabia?
- Is this a separate product or a tier of the main course?
- What does "live" mean — synchronous video, async review, or something else?
- Who can be trained to deliver this? Can Diego train other instructors?
- How does this interact with the module unlock system?

## Design Constraint

Any live instructor model should use the same course structure and lab
content as the Sabia-guided version. The instructor is a delivery variation,
not a different course.
