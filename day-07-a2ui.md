# Day 7: A2UI 1.0, Agents That Reply with Interactive UI

## What it is
A2UI is a Google update that lets an agent respond with interactive UI instead of plain text. The video I watched was titled "A2UI 1.0: Agents that reply with interactive UI."

## Before vs. after
- **Before:** I give an agent a task, it replies with a block of text and a list of options, and I have to type my choice back.
- **After:** The agent shows a small interactive element, like a pop-up. For example, if I ask it to book a meeting, it shows the available days and time slots and I just select one.

## Why it also saves tokens
- Simple interactions, like picking a slot, are handled by regular server code (essentially a Python function) instead of going back through the LLM each time.
- Because the model is called less often, token usage drops noticeably. The video showed a big reduction on its example task. The exact savings will depend on the setup.

## Key takeaways
1. Agents can return interactive UI, not just text.
2. Routine UI interactions run on the server, not through the model.
3. Fewer model calls means lower cost and faster responses.

## Next steps
- Try A2UI in a small agent I build myself.
- Compare a text-only flow against an interactive one.
