# mbd-skills

Skills for Claude that I use every day, shared by [Mariusz Bugajski](https://bugajski.dev/ai).

| Skill | What it does |
|---|---|
| [`daily-press`](daily-press/SKILL.md) | A daily newspaper in English as a Kindle-ready HTML file |
| [`prasowka-dzienna`](prasowka-dzienna/SKILL.md) | The same newspaper in Polish (with Ekstraklasa and Polish studios) |
| [`polecajki-filmowe`](polecajki-filmowe/SKILL.md) | What to watch before Sunday: new films and series on Netflix, HBO Max, Prime Video and Apple TV in Poland, plus cinema releases (in Polish) |
| [`tydzien-w-kielcach`](tydzien-w-kielcach/SKILL.md) | Next week in Kielce and the Świętokrzyskie region: city events, culture, sport, fairs (in Polish) |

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

Polecajki filmowe to trzy listy tego, co obejrzysz do najbliższej niedzieli: filmy i seriale z Netflix, HBO Max, Prime Video i Apple TV w Polsce oraz premiery kinowe. Opis: [bugajski.dev/pl/ai/polecajki-filmowe](https://bugajski.dev/pl/ai/polecajki-filmowe). Wgrywasz `polecajki-filmowe.zip` tak samo jak prasówkę, a w Claude Code kopiujesz katalog `polecajki-filmowe` i piszesz „Co obejrzeć w ten weekend?”. Wystarczy włączone wyszukiwanie w sieci.

Tydzień w Kielcach to raport wydarzeń w Kielcach i okolicy na najbliższy tydzień (od poniedziałku do niedzieli): miasto, kultura, sport, Targi Kielce i imprezy w regionie. Opis: [bugajski.dev/pl/ai/tydzien-w-kielcach](https://bugajski.dev/pl/ai/tydzien-w-kielcach). Wgrywasz `tydzien-w-kielcach.zip` albo kopiujesz katalog `tydzien-w-kielcach` i piszesz „Co się dzieje w Kielcach w przyszłym tygodniu?”.

## License

[MIT](LICENSE)
