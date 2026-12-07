# Garden Skill

A gardening skill for [Claude](https://claude.com/product/claude-code). It works out sowing, planting, pruning and harvest dates from **your own frost dates**, remembers what you grow and what you decided, and keeps a list of garden work with the window in which each job makes sense.

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/d4b8c144-302d-481f-ad04-51339e7b2a81" />

## Who it is for

Gardeners in Europe and North America, in any climate that has a frost season: from short-season northern gardens to mild-winter ones where the ground never freezes. Containers, raised beds, open ground, greenhouse, orchard.

**Not for frost-free climates** (tropics and subtropics). Every date in the skill is counted from a last spring frost and a first autumn frost. Where there are none, the calendar does not apply and the skill says so.

## What it does

- **Dates from your frost dates.** "When do I sow tomatoes?" is answered with a window and a year, computed for your garden, not with a month that is right for somebody else's.
- **Guards where a formula goes wrong.** A sowing date that lands in midwinter darkness, a rule that waits for ground that never freezes, a crop that does not fit a short season: the skill checks for these before it gives a date.
- **Rules by climate.** When to prune a plum or a peach depends on whether your winters are cold, wet or dry. The skill carries the rule for each, with the reasons.
- **A journal of what you saw, planned and decided.** "I decided to buy pepper plants instead of sowing, the window is too dark" is recorded with the reason, so next year starts from there.
- **Tasks with a window and a yearly repeat.** Each job has a first and last sensible day. Jobs that come round every year are carried into the next season automatically.
- **Review on request.** Ask what is due and get three lists: overdue, open now, opening this week. There is no daily digest.
- **Diagnosis before treatment.** Which leaves, where on the leaf, since when; what would confirm the cause and what would overturn it.
- **Photos.** Share a photo of a plant or a problem and it is identified and, if you agree, noted.

## Install

In Claude Code, as a plugin (updates through `/plugin`):

```
/plugin marketplace add avlihachev/claude-skill-garden
/plugin install garden@garden
```

Or as a plain skill folder:

```bash
git clone https://github.com/avlihachev/claude-skill-garden.git ~/.claude/skills/garden
```

Then ask a gardening question. The skill loads by itself.

It is tested in **Claude Code**. It needs a folder on your machine to keep its files, so it also fits **Cowork**. On claude.ai, whether files written by a skill persist between conversations has not been verified; without a folder the skill still answers, but tells you nothing was saved.

## Your data

On first use the skill asks three things (where you garden, your frost dates if you know them, what you grow in) and where to keep your garden files. The default is `~/garden`.

```
~/garden/
├── profile.md    location, frost dates, units, how you grow
├── plants.md     what grows where
├── journal.md    observed / planned / decided / done, newest first
└── tasks.md      jobs with a window, some repeating yearly
```

These are plain markdown files. They are yours: read them, edit them, back them up, keep them in a notes vault.

**They live outside the skill on purpose.** Updating or reinstalling the skill never touches them. The skill remembers the folder in `~/.config/claude-garden/data-path`; if that file is lost, it finds `~/garden` or asks once.

Everything else about your garden is picked up from conversation. There is no form to fill in and no questionnaire per plant.

### Coming from an older version

Earlier versions kept `profile.md`, `plants.md` and `journal.md` inside the skill directory. After updating, the skill notices them and offers to move them to a folder of your choice. Older versions could also write tasks to Obsidian, Linear or OmniFocus; this version keeps tasks in `tasks.md` only. Point the garden folder at your vault if you want them in Obsidian.

## How dates are computed

| What | Window |
|------|--------|
| Sow peppers indoors | last frost − 8..10 weeks |
| Sow tomatoes indoors | last frost − 6..8 weeks |
| Plant potatoes | last frost − 2..4 weeks |
| Transplant tender crops | last frost + 1..2 weeks, nights above 10–12°C |
| Top indeterminate tomatoes | first frost − 4..6 weeks |
| Bring tender plants in | first frost − 2 weeks |

Two gardens, same formulas:

| | Last frost 25 May, ground freezes | Last frost 25 March, ground does not freeze |
|---|---|---|
| Sow peppers | 16–30 March | 14–28 January: too dark for a window, so the skill offers a grow light, a later sowing or bought plants |
| Sow tomatoes | 30 March–13 April | 28 January–11 February, with the same warning |
| Plant out | 1–8 June | 1–8 April |
| Garlic | autumn, a few weeks before the ground freezes; hardneck | mid-autumn to early winter; softneck suits better |

If you do not know your frost dates the skill estimates them from your location, marks them as estimates, and tells you how to confirm them. A hardiness zone is recorded too, but a zone describes how cold winter gets, not when the frosts are.

Units follow you: Celsius and centimetres, or Fahrenheit and inches. The skill replies in the language you write in.

## Reference library

Ten short files the skill reads before answering. They hold the rules a general answer tends to get wrong.

| File | Covers |
|------|--------|
| `timing.md` | germination and seedling temperatures, lead times, hardening off, night temperatures for planting out, grow lights, fleece |
| `vegetables.md` | tomato, potato, garlic, peas, beans, cucurbits, radish and leaf crops, bolting, late sowings |
| `berries.md` | currants, gooseberry, raspberry, strawberry: pruning by fruiting wood, sawfly |
| `fruit-trees.md` | why a tree flowered and set nothing, dieback, the ground around the trunk, young trees |
| `pruning.md` | when to prune each fruit, by climate; how much; telling dead from alive |
| `soil.md` | mixes, heavy clay, mulch, compost, green manure, what to do with spent container mix |
| `fertilizers.md` | what to feed, reading a deficiency, when to stop feeding woody plants |
| `pests.md` | pests and diseases indoors and out, what not to compost |
| `containers.md` | sizes, watering, overwintering plants in pots |
| `common-mistakes.md` | the mistakes that cost a season, as a checklist |

Where European and North American practice differ, the files give both. The region-specific rules were checked against the Royal Horticultural Society and US university extension services. Gardening advice is still local: when your regional extension service or advisory body says otherwise for your area, follow it.

What the skill will not do is tell you which pesticide to buy. What a home gardener may use differs by country, as do rules on burning garden waste, on reporting plant diseases, and in parts of the United States on growing currants and gooseberries at all.

## Optional: live weather

A frost date is an average. For this week's forecast the skill can use [mcp-garden](https://github.com/avlihachev/mcp-garden), a free MCP server (no API keys) with a frost-risk forecast, soil temperature, day length, watering need and soil type. With it installed, the skill checks the forecast before advising you to plant out or uncover.

Without it, or when the weather service does not answer, the skill says it has no forecast and tells you which number to look up. It does not advise as if no frost were coming.

Weather data in mcp-garden comes from [Open-Meteo](https://open-meteo.com/) (CC BY 4.0).

For a larger setup built around the same idea, see [garden-agent](https://github.com/avlihachev/garden-agent).

## How it was built

The skill, the weather server and the agent are the worked example of a free course, [Building an AI agent with Claude Code](https://lihachev.pro/courses/claude-code-garden/): from a first skill to an MCP server to an agent, with the prompts used at each step.

## Updating

```bash
cd ~/.claude/skills/garden && git pull
```

Your garden folder is not affected.

## License

MIT
