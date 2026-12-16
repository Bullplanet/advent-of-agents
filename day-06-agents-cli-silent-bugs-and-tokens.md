# Day 6: Fix silent agent bugs and cut token spend with Agents CLI

Part of my Advent of Agents learning log. Earlier days are in the other files in this repo.

This day felt well above my current level, but I'm logging what I did catch.

## What it covered

- **Silent agent bugs:** the video discussed why an agent call can return an HTTP 200 (success) code while the result is still wrong. I only partly followed this one, so I'm marking it to rewatch.
- **Installing Agents CLI:** one command sets it up:

  ```bash
  uvx google-agents-cli setup
  ```

  If it's already installed, `agents-cli update` refreshes it.

## Tips to use fewer tokens

- Use lighter (cheaper) models for easy work and save the bigger model for hard steps. This matches the Hydrogen vs. Neon advice from day 5.
- Use static instructions.
- Keep payloads smaller.

## To verify when I rewatch

- The exact explanation of the HTTP 200 problem.
- The presenter suggested checking out ADK (Agent Development Kit) and said the newer version has something to do with two frameworks. I didn't catch the details.

## Takeaway

One setup command gets Agents CLI running, and lighter models, static instructions, and smaller payloads cut token spend.
