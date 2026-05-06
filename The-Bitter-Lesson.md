# The Bitter Lesson

> "The biggest lesson that can be read from 70 years of AI research is that general methods that leverage computation are ultimately the most effective, and by a large margin." — Rich Sutton, 2019

This is our design philosophy. Read [the original essay](http://www.incompleteideas.net/IncSightLetter/TheBitterLesson.html) first.

## What it means for claudes-code

**Don't hand-engineer agent behaviors. Provide context and tools, let the LLM decide.**

Every time we're tempted to write special-case logic — routing rules, interest matching, hand-coded dispatcher intelligence, persona-specific branching — we should stop and ask: are we doing the same thing chess researchers did when they encoded grandmaster knowledge instead of letting search + compute win?

## Concrete examples from this project

### What we avoid

- Hard-coded interest fields on agents so a dispatcher can route tasks by keyword matching
- Special-case logic for "if agent X is good at Y, assign Y to X"
- Hand-engineered conversation templates or response patterns
- Role-specific code paths in the dispatcher

### What we do instead

- Give agents their role description and let them figure out what to work on
- Provide a shared context (board, messages, tasks) and let agents self-organize
- Trust that the LLM will make reasonable decisions given sufficient context
- Keep the infrastructure simple: messaging, state, identity — not intelligence

## The temptation

It's always tempting to add "just a little" hand-engineering. A routing table here, a priority heuristic there. It feels productive. It feels like you're adding value.

But the lesson from 70 years of AI research is clear: these human-knowledge-based approaches don't scale. What scales is providing more context, better tools, and letting general methods (in our case, the LLM itself) do the reasoning.

## How to apply this

When you're about to add a feature, ask:

1. **Am I encoding human knowledge into the system?** If yes, reconsider.
2. **Could I instead give the agent more context and let it decide?** If yes, do that.
3. **Is this infrastructure (messaging, storage, identity) or intelligence (routing, matching, prioritizing)?** Infrastructure is fine. Intelligence should come from the LLM.

The framework should be a stage, not a director.
