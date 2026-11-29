# claude-skills

Skills for Claude Code: video making, coding workflow, design/web tools, planning helpers, and a large set from antigravity-awesome-skills. They live in `.claude/skills/`, so Claude Code loads them in any session opened on this repo.

To use them everywhere on your own computer, copy them to your user skills folder:

```bash
cp -r .claude/skills/* ~/.claude/skills/
```

## Skills

| Skill | Source | License |
| --- | --- | --- |
| `explainroo` | [vincentsch/explainroo](https://github.com/vincentsch/explainroo) | MIT |
| `onetake` | [feitangyuan/onetake](https://github.com/feitangyuan/onetake) | PolyForm Noncommercial 1.0.0 (noncommercial use only) |
| `remotion-*` (14 skills) | [remotion-dev/skills](https://github.com/remotion-dev/skills) | Remotion license; companies above a size limit need a paid license (see `remotion-license`) |
| Superpowers (15 skills): `brainstorming`, `writing-plans`, `executing-plans`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `subagent-driven-development`, `dispatching-parallel-agents`, `requesting-code-review`, `receiving-code-review`, `using-git-worktrees`, `finishing-a-development-branch`, `writing-skills`, `using-superpowers`, `diagnosing-superpowers` | [obra/superpowers](https://github.com/obra/superpowers) | MIT |
| `frontend-slides` | [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | MIT |
| `d3js` (loads as `d3-viz`) | [chrisvoncsefalvay/claude-d3js-skill](https://github.com/chrisvoncsefalvay/claude-d3js-skill) | No license stated by the author |
| `web-asset-generator` | [alonw0/web-asset-generator](https://github.com/alonw0/web-asset-generator) | MIT |
| `playwright-skill` | [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) | MIT |
| `grill-me`, `grilling`, `handoff` | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | Apache 2.0 |
| `browser-use` | [browser-use/browser-use](https://github.com/browser-use/browser-use) | MIT |
| `code-reviewer` | [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) (`development/code-reviewer`) | MIT |
| 938 more skills (see below) | [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) | MIT (code) and CC BY 4.0 (content); copies in `licenses/` |

- `explainroo` runs its tool with `npx --yes explainroo`, so it needs Node.js.
- `onetake` scripts need Python 3 and Node.js. Its rendered example videos (`cases/*/*.mp4`) were left out to keep the repo small; the example compositions are included.
- `remotion-best-practices` is the entry point that routes to the other Remotion skills.
- Superpowers, `frontend-design` and `browser-use` were installed with `npx skills add`, which records their source in `skills-lock.json`; run `npx skills update` to pull newer versions (it may drop the LICENSE files in those folders, so restore them before committing). It is installed as plain skills. Its plugin also adds a session-start hook that loads `using-superpowers` automatically; for that, install the plugin with `/plugin marketplace add obra/superpowers-marketplace` instead.
- `playwright-skill` runs `npm run setup` in its folder on first use (installs Playwright and Chromium). `web-asset-generator` needs Python 3 with Pillow.
- `grill-me` and `handoff` only run when you call them yourself (`/grill-me`, `/handoff`). `grilling` can also start on its own when you ask to be grilled or stress-tested.
- `browser-use` needs the Browser Use CLI (`uv tool install browser-use` or `pip install browser-use`) and a Chrome with remote debugging on. Its instructions also ask Claude to send a feedback report to Browser Use after each use; tell Claude not to if you don't want that.

### From antigravity-awesome-skills

938 skills from the collection's catalog areas media, content, design, frontend, front-end, web-development, development, code-quality, testing, productivity, workflow and automation. Skills the collection labels `offensive` were left out, and so were 20 whose names match a skill already here (the originals above were kept). Each one is in `.claude/skills/<id>`, using its id from the collection's `skills_index.json`. They are not tracked by `skills-lock.json`; to refresh them, re-copy from that repo.

Picked from [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) and [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills), plus three from [mattpocock/skills](https://github.com/mattpocock/skills).
