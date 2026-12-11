# Carlengz

## Codex skills

This repository contains the `talking-head` skill for Codex:

- Skill definition: `.agents/skills/talking-head/SKILL.md`
- Scripts and dependencies: `.agents/skills/talking-head/`

Install the skill dependencies and verify the command:

```bash
pnpm --dir .agents/skills/talking-head install --frozen-lockfile
node .agents/skills/talking-head/scripts/talking-head.mjs --help
```

The skill creates AI talking-head videos from photos plus a voice recording, or from a self-recorded video. It requires Node.js 22+, FFmpeg/FFprobe, `FAL_KEY`, and `ELEVENLABS_API_KEY`.