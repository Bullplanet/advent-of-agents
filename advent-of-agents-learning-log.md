# Advent of Agents: Learning Log

My notes from Google's Advent of Agents 30-day challenge. This is a learning log, not a code project. It records what I watched, what I tried, and what I learned.

## Day 1: How agents work and where to use them

- A Google presenter showed Gemini agents across four surfaces: desktop app, workspace, mobile, and CLI.
- Example I remember: a team has a product launch in one week. One request to Gemini produces a plan for the week, a tracker with owners for each part, and a promo video for the product.
- Desktop vs CLI: same capability, different comfort level. Desktop suits people who don't live in the terminal. CLI suits developers.
- My pick: desktop for now. Goal: try one small CLI task to get comfortable.

**Takeaway:** One request can produce a plan, a tracker, and a video, and the surface you use mostly depends on your style.

## Day 2: Explainer videos with Antigravity

- Peter Yang showed how to use Antigravity to make explainer videos, using "how does a black hole work" as the example.
- His key point: don't stop at version one. Iterate with feedback.

### My hands-on run (topic: why adventure makes us happier)

Setup: installed Antigravity on my MacBook Air, opened a fresh `antigravity-practice` folder as the workspace, used the free tier with the model set to low.

**Version 1 prompt**
> Make a short motion explainer video on why adventure makes us happier, with a few vivid examples like hiking, travel, and trying new sports.

Result: an HTML page that felt like slides with a few moving parts.

**Version 2 prompt (feedback)**
> Make this feel like a real video, not slides. Replace plain explanations with vivid, engaging examples. Use continuous motion, smooth scene transitions, and dynamic visuals throughout, so nothing feels like a static slide.

Result: it felt like a video now, but the backgrounds were plain and text-heavy.

**Version 3 prompt (feedback)**
> Version two is better. Now replace the plain backgrounds with relevant images and video clips, like hiking, climbing, and travel scenes, and make it more engaging. Use only royalty-free sources, and credit them.

Result: real-life imagery with credits to the original creators. It felt like watching something real.

### What I learned

- Each round of specific feedback changed one thing: slides, then motion, then real imagery.
- Asking for royalty-free sources and credits up front is a good habit.
- The output was an HTML page with no sound. A rendered video with voiceover needs a paid add-on, which I skipped for now.
- Setup hiccup: Antigravity said my account wasn't eligible until I finished Google's account verification and fixed my payments profile.

**Takeaway:** Version one looked like slides, and it took three rounds of specific feedback to get something that felt like a real video.

## Next

- Try one small task in the CLI.
- Remake the adventure video with voiceover once I know the free credit limits.
