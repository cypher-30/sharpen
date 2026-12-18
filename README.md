# Sharpen

A Claude Code plugin that helps you ask for things clearly, and gives Claude ground rules for doing them properly.

It doesn't train or change the model. It's a set of instructions, based on patterns in how one person works with Claude Code: what got good results, and what went wrong.

## What's in it

| Skill | What it does |
|---|---|
| `/sharpen:sharpen` | Turns a rough request into a clear prompt and tells you what was missing |
| `/sharpen:ground-rules` | How Claude should work: read first, look before deleting, test the real thing, mark strictly |
| `/sharpen:explore` | Something feels off but you don't know what: critique and options, no changes |
| `/sharpen:bigtask` | Turns a large request into a brief, then a plan |
| `/sharpen:handoff` | Saves where you stopped so a new session can continue |

Claude can also load these by itself when a request matches.

## Install

In Claude Code:

```
/plugin marketplace add cypher-30/sharpen
/plugin install sharpen@cypher-30-sharpen
```

Try it:

```
/sharpen:sharpen my website looks off and the form is broken fix it
```

## Make it always on

Claude decides when to load a skill, so it may not load the ground rules every time. To apply the main ones in every session, add this to `~/.claude/CLAUDE.md`:

```
- Read a project's handoff file and README before asking me to explain it.
- Account for every ask in my message, including buried ones.
- Before deleting, show me what is inside and what uses it.
- Test the real thing before saying it's done, and say what you didn't check.
- When I ask you to judge my work, be strict and show where marks were lost.
```

## Make it yours

These rules came from someone else's habits. Edit or delete any that don't fit. The quickest way to improve them: when you correct Claude about the same thing twice, write it down as a rule.

## License

MIT
