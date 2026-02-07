# Wagtail Cursor Skill

A [Cursor](https://cursor.com) Agent Skill for building and extending [Wagtail](https://wagtail.org/) CMS sites. It teaches the agent how to work with Page models, StreamField, blocks, snippets, admin panels, templates, and the bundled Wagtail docs.

## What’s in this repo

- **SKILL.md** — Main skill instructions (when to use, core concepts, quick patterns, doc map).
- **reference.md** — Fast lookup for imports, panel conventions, StreamField, and testing.
- **docs/** — Official Wagtail documentation (mirrored from [wagtail/wagtail](https://github.com/wagtail/wagtail/tree/main/docs)) so the agent can read authoritative docs without leaving the skill.

## Publish to GitHub

1. Create a new repository on GitHub (e.g. `wagtail-cursor-skill`). Do **not** initialize it with a README (this repo already has one).
2. From this folder, add the remote and push:

   ```bash
   cd path/to/wagtail-cursor-skill
   git remote add origin https://github.com/YOUR_USERNAME/wagtail-cursor-skill.git
   git push -u origin main
   ```

3. In the README install instructions below, replace `YOUR_USERNAME` with your GitHub username (or use the repo URL from GitHub).

## Install

Cursor loads skills from **`~/.cursor/skills/`**. Install this skill so it lives at **`~/.cursor/skills/wagtail/`** (the skill’s paths expect that location).

**Option A — Clone into the skills folder**

```bash
git clone https://github.com/YOUR_USERNAME/wagtail-cursor-skill.git ~/.cursor/skills/wagtail
```

**Option B — Clone elsewhere, then symlink**

```bash
git clone https://github.com/YOUR_USERNAME/wagtail-cursor-skill.git ~/code/wagtail-cursor-skill
ln -s ~/code/wagtail-cursor-skill ~/.cursor/skills/wagtail
```

**Option C — Copy**

```bash
git clone https://github.com/YOUR_USERNAME/wagtail-cursor-skill.git /tmp/wagtail-cursor-skill
cp -r /tmp/wagtail-cursor-skill ~/.cursor/skills/wagtail
```

Restart Cursor (or reload) so it picks up the skill.

## When the skill applies

The agent will use this skill when you’re working on Wagtail or say things like:

- “Add a new page type” / “Wagtail page model”
- “StreamField block” / “custom block”
- “Wagtail snippet”
- “Page template” / “get_context”
- “Wagtail panels” / “parent_page_types”
- “Wagtail migration” / “Django CMS”

## Updating the bundled docs

The `docs/` folder is a copy of [wagtail/wagtail/docs](https://github.com/wagtail/wagtail/tree/main/docs). To refresh:

```bash
cd ~/.cursor/skills/wagtail
git clone --depth 1 https://github.com/wagtail/wagtail.git /tmp/wagtail
rm -rf docs && cp -r /tmp/wagtail/docs docs
rm -rf /tmp/wagtail
```

(If this repo is your clone, run the same from your repo and commit the updated `docs/`.)

## License

This skill is MIT-licensed. The Wagtail documentation in `docs/` is from the [Wagtail project](https://github.com/wagtail/wagtail) (BSD-3-Clause).
