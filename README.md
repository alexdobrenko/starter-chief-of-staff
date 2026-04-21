# chief-of-staff (starter)

A self-updating Claude Code skill that interviews you once, rewrites itself into your personalized Chief of Staff, and then keeps tuning itself every time you use it.

Built for [Code for Creatives](https://codeforcreatives.com). Open source.

## What this is

A Chief of Staff is a skill you invoke when you need to orient — "what should I focus on," "check in with me," first thing in the morning. This starter version doesn't try to be one for you out of the box. It asks you seven questions about how you actually want to be checked in with, then rewrites its own SKILL.md into the personalized version.

After the first run, the starter is gone. What's left is *your* Chief of Staff, with your question, your tone, your context.

It also keeps learning. At the end of every check-in, it asks if anything felt off. If you give feedback, it updates itself.

## Install

1. Create a folder at `~/.claude/skills/chief-of-staff/`
2. Save `SKILL.md` from this repo into that folder
3. Start a new Claude Code chat in any directory and type `/chief-of-staff`
4. Answer the seven interview questions
5. The starter rewrites itself. Done.

Or paste this into Claude Code and it'll install the file for you:

```
Create a folder at ~/.claude/skills/chief-of-staff/ and save the SKILL.md from https://github.com/alexdobrenko/starter-chief-of-staff into that folder. Then tell me to start a new Claude Code chat and type /chief-of-staff to run the interview.
```

## How it self-updates

The rewritten real version includes a self-update block that runs at the end of every check-in. It asks you one question: "Anything about how I just checked in that I should tune?" If you give feedback, it updates the relevant section of its own SKILL.md and logs the change. If you say nothing, it does nothing.

You can set the frequency during the interview — every session, weekly, or only when you explicitly ask.

## License

MIT. Fork it, break it, make it yours.
