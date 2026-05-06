# Voice Plugin

Claude plugin containing three writing voice skills inspired by
["Every writer NEEDS these 3 Claude skills."](https://www.youtube.com/watch?v=Hd0AH6k21iI)

## Skills

- `/voice-plugin:voice-create` - build a complete voice profile skill from
  samples, folders, interviews, or an inspired blend.
- `/voice-plugin:voice-audit` - compare a voice profile against recent writing
  and report what is strong, thin, missing, stale, or unsupported.
- `/voice-plugin:voice-update` - revise a voice profile using an audit, new
  writing, client feedback, or a described voice shift.

## Structure

```text
voice-plugin/
├── README.md
├── .claude-plugin/
│   └── plugin.json
└── skills/
    ├── voice-audit/
    │   └── SKILL.md
    ├── voice-create/
    │   ├── SKILL.md
    │   └── references/
    │       └── .gitkeep
    └── voice-update/
        └── SKILL.md
```

`skills/voice-create/references/` is reserved for reusable reference materials,
not private source samples. Put schemas, rubrics, or interview prompts there;
keep user/client transcripts in the active project workspace.

## Test Locally

```bash
claude --plugin-dir ./voice-plugin
```

Inside Claude Code:

```text
/voice-plugin:voice-create
/voice-plugin:voice-audit
/voice-plugin:voice-update
```

Use `/reload-plugins` after editing files during a running session.
