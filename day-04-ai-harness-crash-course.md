# Day 4: AI harness crash course

Part of my Advent of Agents learning log. Earlier days: `advent-of-agents-learning-log.md` (days 1 and 2) and `day-03-gemini-for-business.md`.

The day covered what happens behind the scenes when you give an AI coding agent a task. The example: "create a button to download a CSV file with the data we have."

## The core loop

1. The model reads the task.
2. It writes the code.
3. It tests the code to check whether the output is what was actually needed.
4. If it isn't, it goes back around the loop and tries again.

## Parts of a harness

- **Session:** the whole working conversation, for example building the CSV download.
- **State:** the specific details being tracked inside that session, for example "only include the email and full name."
- **Long-term memory:** what carries over to later sessions.

## Three ways to evaluate the output

Once the agent gives an answer, how do we know it's what we wanted?

- **Deterministic checks:** write code that checks for an exact match. For example, if it should return 10 contacts with name and email, verify that the output matches exactly.
- **Model as judge:** tell another model what we need and what good output looks like, and let it judge whether the result matches, including quality of writing.
- **Human review:** a person checks the output, especially the experience of using it.

All three can be used together on the same task.

## Takeaway

Evaluation works in layers: code checks the exact match, a model judges the quality, and a human judges the experience.
