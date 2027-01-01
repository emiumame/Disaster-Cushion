# Disaster Cushion

Disaster Cushion helps you prepare, in calm times, a personal disaster sheet with Claude, fitted to how you actually live. The sheet has two sides:

1. In the moment: first actions, emergency numbers, contacts, places and routes to avoid, the way home, meeting points
2. In advance: water and supplies, saving maps for offline use, preparation for the place you live

You can make one for yourself, or for a family member who would find it hard to make one, such as an older parent or a child.

It works in any country and in any language. Answer in your own language, and the sheet is written in that language.

## Install

In Claude Code, run:

```
/plugin install disaster-cushion --marketplace emiumame/disaster-cushion
```

## What is inside

- `skills/prep-interview/SKILL.md`: how the conversation goes, and how the sheet is put together
- `skills/local-hazard-research/SKILL.md`: how to check official disaster information for your country and area, and the terms for using that data

It contains written instructions only, with no code. It does not send anything to outside servers and does not store anything.

## How your information is handled

- Claude asks only what the sheet needs. You can skip any question.
- Your answers are used only inside the conversation. This plugin does not save them anywhere.
- Health is asked about only in terms of how it affects what you do, such as "my medicine is only at home". Claude does not ask for the name of any condition.
- This is not medical or legal advice, and it does not replace official information.

## Example prompts

1. "I want to make a sheet for myself to look at during a power cut or an earthquake."
2. "I want to make one for my mother, who lives alone, in simple words."
3. "I commute by subway. I want to check, with official information, which places to avoid in heavy rain."

## Trying it with made-up answers

To see how it works without giving real information, answer like this:

1. Who it is for: myself, in everyday words
2. Country and area: Japan, a city by a river
3. Where I live: near a river, I often use the subway
4. My situation: I pick up a child from nursery
5. Meeting point: the playground of the nearby elementary school

## Support

For questions, use the contact shown on this plugin's page in the Claude directory.

## License

Apache License 2.0. See LICENSE and NOTICE.
