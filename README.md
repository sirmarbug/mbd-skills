# mbd-skills

Skills for Claude that I use every day, shared by [Mariusz Bugajski](https://bugajski.dev/ai).

| Skill | What it does |
|---|---|
| [`daily-press`](daily-press/SKILL.md) | A daily newspaper in English as a Kindle-ready HTML file |
| [`prasowka-dzienna`](prasowka-dzienna/SKILL.md) | The same newspaper in Polish (with Ekstraklasa and Polish studios) |

## Install

You need web search and code execution turned on in Claude.

**Claude app:** download the skill's ZIP from the [latest release](https://github.com/sirmarbug/mbd-skills/releases/latest), then go to **Customize → Skills**, click **+**, choose **Create skill → Upload a skill** and pick the ZIP.

**Claude Code:**

```bash
git clone https://github.com/sirmarbug/mbd-skills.git
mkdir -p ~/.claude/skills
cp -R mbd-skills/daily-press ~/.claude/skills/
```

Then type `/daily-press` or ask: "Make today's daily press".

## Po polsku

Skille do Claude'a, z których korzystam na co dzień. Opis prasówki: [bugajski.dev/pl/ai/daily-press](https://bugajski.dev/pl/ai/daily-press).

Pobierz `prasowka-dzienna.zip` z [najnowszego wydania](https://github.com/sirmarbug/mbd-skills/releases/latest) i wgraj go w aplikacji Claude: **Customize → Skills → + → Create skill → Upload a skill**. W Claude Code skopiuj katalog `prasowka-dzienna` do `~/.claude/skills/` i napisz „Zrób mi dzisiejszą prasówkę”.

## License

[MIT](LICENSE)
