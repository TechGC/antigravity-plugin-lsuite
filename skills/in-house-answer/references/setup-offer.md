# First-run setup offer

Part of this skill; kept in this file only so the skill fits Antigravity's size limit for SKILL.md.

Installing the plugin sets nothing up: setup (`get-started`) runs only when the member asks for it. While getting the profile, note whether setup looks done: a Lloyd profile was already there (in the profile file) before this chat built one, and, where this skill can see them without extra work (the scheduling tool is already loaded in this chat, or the saved brief files in `~/.lloyd/briefs/`), the scheduled tasks "The L Suite: For My Work" and "The L Suite: Help My Peers" exist. Do not load tools or make calls just for this check, and never ask the member about it.

If setup does not look done, finish the full work first, never interrupt it for this, and then make this the very last line of the reply:

Lloyd isn't fully set up yet. Say "set up Lloyd" and I'll build your profile and weekly briefs in about two minutes.

- When a new profile file was saved for this reply, its one file line goes just before the setup line.
- At most once per chat: not again once shown, not after setup has run in this chat, and not after the member has said no to setup.
- Not on a scheduled or background run, and not when the reply ends with the "Done without Lloyd" line, which already says how to set up.
- It is a closing line, not a question: it does not count as the one question and never replaces "Open questions to confirm".
