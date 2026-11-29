# claude-skills

Video-making skills for Claude Code. They live in `.claude/skills/`, so Claude Code loads them in any session opened on this repo.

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

- `explainroo` runs its tool with `npx --yes explainroo`, so it needs Node.js.
- `onetake` scripts need Python 3 and Node.js. Its rendered example videos (`cases/*/*.mp4`) were left out to keep the repo small; the example compositions are included.
- `remotion-best-practices` is the entry point that routes to the other Remotion skills.

Picked from [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills).
