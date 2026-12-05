# Changelog

## 0.1.0 (2026-12-05)

- Initial release. Drafts one X (Twitter) package for an open-source tool: a link-free main post (pain, reframe, proof, a call to action that points at the reply) and a first reply with the repo URL, so a reader can star or fork it. Plain technical voice. Drafts only; the author presses Post.
- `scripts/check_package.py` checks the mechanical rules (no link in the main post, 280-character limit, repo URL in the first reply, no `npx` or install CTA, no hashtag spam).
- Overlap check done against Skillsmith skills: complements `platform-content` (threads, calendars, other platforms), `wordsmith` (edits to a post already written), `findable` (README and About), and `sales-copy`. See the README and `evals/trigger-cases.md` for the boundaries.
- Tests: 14 script tests pass; `check_skill.py` 0 fail, 1 warn (PyYAML not installed); 10 trigger cases reviewed by hand, not executed in a live session. The six eval prompts are the cases first written for this skill.
