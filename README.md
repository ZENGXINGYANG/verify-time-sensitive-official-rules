# verify-time-sensitive-official-rules

**Version:** v0.1.0

A small skill for anyone who states time-sensitive rules — in a briefing, a memo, or an answer: **check the official publisher before you repeat a claim, and re-check on the day it matters.**

## Use when

- Before you state the status or deadline of an announced, published, or expiring official rule.
- When a briefing repeats a claim from an earlier answer on the expiry date, the deadline date, or a later morning.
- When a decision — a filing, a payment, or travel — turns on whether a rule is announced, published, or already effective.

## The problem

An announcement, a news report, and a published official document are three different states, but they are easy to confuse: a claim that a rule has no formal document can be wrong the day after it was true, and a deadline paraphrased the wrong way round can move the last day by one.

## The fix

Three habits, in order:

1. **Separate announcement from publication.** State a rule as published only after you open the official publisher, verify the published official document and its publication date, and record its document number if available; if you have a dated announcement but have not verified a published official document, describe it as announced and its publication status as unconfirmed; before stating that a rule is effective, verify its effective window, any applicable commencement conditions, and any subsequent official amendment, suspension or withdrawal.
2. **Re-check on the day it matters.** Re-open the official publisher on the expiry date, the deadline date, and the morning a briefing repeats the claim, and replace the carried claim with the fresh result before you repeat it.
3. **Quote deadlines exactly.** Quote the boundary wording as the document writes it — before a date is not on a date, starting on a date is not starting after a date — and give the official source link, publication date, document number if available, and relevant deadline or effective window with every time-sensitive rule claim.

## Example

An announcement dated 2026-09-28 said a suspension would be extended to 2027-01-10. Stating on 2026-11-10 that no formal extension document existed was wrong: the publishing ministries' Announcement No. 58 had already been published on 2026-11-09, effective 2026-11-11 to 2027-01-10. The announcement was real; the publication was already real too, as confirmed by the official publisher's page.

Sources: [the 2026-09-28 announcement](https://www.mofcom.gov.cn/syxwfb/art/2026/art_d9ea01824fc44fd8a29f7dc3f8ca9c72.html) · [Announcement No. 58](https://www.mofcom.gov.cn/zfxxgk/gkml/art/2026/art_49ee4b8ac7f14aa892b9e66c14f7a328.html)

## Install

Run the commands below from the root of the cloned repository.

If a folder with this skill's name already exists in the destination, inspect it before copying.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r verify-time-sensitive-official-rules ~/.claude/skills/
```

Claude Code normally detects changes to this directory during the current session; if the skill does not appear, run `/reload-skills`.

**Codex** (user skills):

```sh
mkdir -p ~/.agents/skills/
cp -r verify-time-sensitive-official-rules ~/.agents/skills/
```

Check that the skill appears with `/skills` in a Codex session; if it does not, restart Codex.

**Other tools:** copy the `verify-time-sensitive-official-rules` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first.

For current installation and discovery behavior, see the [Claude Code skills documentation](https://code.claude.com/docs/en/skills) and the [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills).

## Contents

- `verify-time-sensitive-official-rules/SKILL.md` — the skill itself.

## Scope

- For: stating the status, deadline, or effective window of any time-sensitive official rule — legal, policy, filing, payment, or travel.
- Not for: checking product prices or stock (pair with a live page check for that), or general research without a deadline at stake.

## Origin

Distilled from practical lessons in briefing work: an announced-versus-published mix-up and a deadline-boundary paraphrase that each moved the answer by a day.

## Feedback

Issues and suggestions are welcome — open an issue on this repository.

## License

MIT — see the `LICENSE` file.
