# Advanced English Scenario Videos

An adapted VideoExpress workflow for higher-level English teaching videos lasting 2–4 minutes. Give the assistant a teaching point and scenario, optionally upload character images, and receive a complete Markdown lesson packet for manual production in VideoExpress.

The videos teach advanced, practical English through believable situations: negotiation, disagreement, diplomacy, persuasion, workplace communication, academic discussion, interviews, presentations, idioms, register, nuance and pragmatic meaning.

## Defaults

- Runtime: 2–4 minutes
- Format: 16:9 by default; 9:16 if requested
- Cast: uploaded or newly defined recurring characters
- Language: English demonstrating the requested teaching point
- Voices: suitable English voices with stable character accents and delivery
- Output: scene-by-scene image prompt immediately followed by paired image-to-multishot VideoExpress prompt

## What to provide

Give a teaching point, scenario, learner level or target audience, optional character images and names, desired accents, format and length. The workflow chooses suitable voices when none are specified, then records the choice in VOICE_REGISTRY.md for reuse.

## Files

| File | Purpose |
|---|---|
| SYSTEM_PROMPT.md | Full assistant instructions |
| VOICE_REGISTRY.md | Persistent character accents and voice assignments |
| CHARACTER_REGISTRY.md | Reusable character identity records |
| templates/lesson-output.md | Required Markdown output format |

Adapted from [Slow English Learning Videos](https://github.com/ai-playbooks/slow_english_learning_videos).
