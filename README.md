# x-growth-post

An agent skill that drafts X (Twitter) launch posts for open-source dev tools: a link-free hook post plus a first reply with the repo link, written to earn stars and forks. Plain technical voice, no hype. Drafts only, you press Post. Works with Claude Code, Cursor and similar agents.

```
npx skills add arm-pz/x-growth-post
```

Also on ClawHub: https://clawhub.ai/arm-pz/skills/x-growth-post

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). It needs `python3` (standard library only) if you want the package checker.

Check it loaded: the skill `x-growth-post` appears in your agent's skill list.

The install line above is for this skill. The skill itself must not put an install command in a post or a reply.

## Ask it things like

- "Draft one X post to get stars on the skills repo. Main post and first reply. I'll press Post."
- "Roast this concept, then draft the Skillsmith post for @Abdulrahmanpz."
- "The repo needs more stars. Give me something I can post on X tonight. Don't post it."

## What it writes

Every draft is one package. The main post names a pain the reader already feels, says what works instead, proves it with a fact you can check, and points at the first reply. The reply holds the repo URL and asks for a star or a fork. No `npx`, no invented numbers, and nothing is posted.

## What it does not do

- Threads, calendars, or posts for other platforms: use `platform-content`.
- Sales pages and ads: use `sales-copy`.
- Rewriting a post already written: use `wordsmith`.
- README, GitHub About, or directory listing work: use `findable`.
- Posting, mass-reply, likes, follows or DMs. It only hands back a draft.

This is not a general X-growth or algorithm-audit skill. Nearby names do a different job: [xxlaura/x-growth-skill](https://github.com/xxlaura/x-growth-skill) and the [x-growth](https://www.skills.sh/social-media-skills/skills/x-growth) family write broader content calendars, replies and algorithm-aware posts. This one is only the link-free launch post plus the repo-link reply, aimed at stars and forks. No other GitHub repo, skills.sh listing or ClawHub skill used the exact slug `x-growth-post` when this was checked on 5 Dec 2026, besides [arm-pz/x-growth-post](https://github.com/arm-pz/x-growth-post).

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | The method, ground rules and pre-ship checklist |
| `references/examples.md` | Worked packages, a roast-first rewrite, and a bad-versus-good pair |
| `references/trigger-cases.md` | Should-trigger and should-not-trigger cases, including neighbour-skill overlap |
| `scripts/check_package.py` | Checks a draft: no link in the main post, 280 or fewer characters, repo URL in the first reply, no `npx` CTA, no hashtag spam |
| `scripts/test_check_package.py` | Self-check: `python3 -I scripts/test_check_package.py` |
| `evals/` | The six eval prompts carried over from the first draft, plus trigger cases |

## Test results (0.1.0)

- Script self-check: 14 tests pass (`python3 -I scripts/test_check_package.py`).
- `check_skill.py`: 0 fail, 1 warn (PyYAML not installed; 560 description characters, 60 body lines).
- Trigger cases: 10 reviewed by hand from the description, 0 executed in a live agent session.

## Licence

MIT-0. See `LICENSE`.

Part of [Skillsmith](https://skillsmith.tech).
