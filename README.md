# ChatGPT-Plugin-Creator

Building customized AI assistants using ChatGPT Plugin Creator, reusable skills, custom instructions, and no-code prompt engineering.

## AI Recipe Assistant

[AI Recipe Assistant](ai-recipe-assistant/) is a skills-only ChatGPT plugin that helps beginner cooks find recipes and prepare meals with the ingredients they have. It responds in English and uses custom instructions to guide each answer. It requires no external APIs or tools.

- Suggests meals based on available ingredients and adapts recipes to serving size, dietary preferences, equipment, and time.
- Provides exact ingredient quantities, preparation and cooking times, and step-by-step directions.
- Explains heat settings, how to tell when food is done, and unfamiliar cooking techniques.
- Offers ingredient substitutions, serving suggestions, and practical cooking tips.

## Example Prompts

- “I have eggs, potatoes, and onions. What can I make for two people?”
- “I’ve never cooked before. Walk me through making red lentil soup.”
- “Can I make this recipe without dairy?”

## Plugin Files

| File | Purpose |
| --- | --- |
| [plugin.json](ai-recipe-assistant/plugin.json) | Plugin metadata and configuration |
| [SKILL.md](ai-recipe-assistant/skills/recipe-assistant/SKILL.md) | Recipe workflow, response format, and cooking guidance |
| [icon.svg](ai-recipe-assistant/assets/icon.svg) | Plugin icon |

## Customizing the Assistant

Edit [SKILL.md](ai-recipe-assistant/skills/recipe-assistant/SKILL.md) to change the response language, recipe format, or level of detail. Commit the changes to track them in this repository. Update the installed plugin separately to apply the revised instructions in ChatGPT.

## License

[MIT License](LICENSE)
