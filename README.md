# creator-skills

Agent skills for creators, from [Ash Harris](https://orgrowth.ai). Install one command, then talk to your agent.

## Install

```bash
npx skills add Ashley-Harris/creator-skills
```

To pick a single skill instead of all of them:

```bash
npx skills add Ashley-Harris/creator-skills --skill carousel-generator
```

To see what's in here without installing anything:

```bash
npx skills add Ashley-Harris/creator-skills --list
```

Prefer to read before you run? Every file here is plain text. Browse `skills/` and read the `SKILL.md` you care about; that file *is* the skill, and the only code that ever executes is the export script sitting next to it.

## Skills

### `carousel-generator`

Turns a topic into a finished Instagram carousel: it writes the slide-by-slide copy first, builds the hook slide, lays out the rest in your brand, previews the whole thing as a swipeable fake Instagram post, and exports 1080x1440 (3:4) PNGs ready to upload.

Walkthrough video: **[Claude + Carousels = Cheat Code](https://youtu.be/KFnM1IWzaxA)**

On the first run it sets itself up. Point it at your website and it reads your real colours and fonts and builds a design bundle from them, so slides come out looking like your brand rather than a template. No website yet? Give it two colours and it works from that.

**Requirements.** Node, and an agent that reads skills (Claude Code, or anything the `skills` CLI supports). The exporter installs Playwright on first use, which downloads a browser once; the skill handles that for you and tells you what it's doing.

**Optional image tool.** The hook slide can feature a generated photo of you, which is the highest-converting slide. That uses Higgsfield over MCP. A skills package can't carry MCP config, so wire it up once yourself:

```bash
claude mcp add --transport http higgsfield https://mcp.higgsfield.ai/mcp
```

Skip it if you like; text hook slides work well, and the anatomy matters more than the artwork.

## Adding a skill to this repo

One folder per skill under `skills/`, each with a `SKILL.md` whose YAML frontmatter carries `name` and `description`. Supporting scripts live in the same folder and travel with it on install.
