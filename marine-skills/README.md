# Marine Skills

Two skills for marine and offshore oil and gas work. They are kept separate from the repository's example skills and are not part of the plugin marketplace.

| Skill | Use it to |
|---|---|
| `marine-search` | Find and verify standards, regulations, class rules, vessel options and technical references. Gives a source log with editions, dates and confidence levels. |
| `marine-project-plan` | Build a development plan for marine works, using the 12-section structure. Run `marine-search` first to verify the technical basis. |

## Install (Claude Code)

Copy both folders to your personal skills folder once:

```bash
mkdir -p ~/.claude/skills
cp -r marine-skills/marine-search marine-skills/marine-project-plan ~/.claude/skills/
```

Start a new Claude Code session. Then ask in plain language, for example: "Use marine-search to find the current requirements for..."

## Install (Claude.ai)

Zip each skill folder (`marine-search` and `marine-project-plan`) and upload each zip under your skills settings.

## Example prompts

**Search**
- "Use marine-search to summarize the marine warranty survey requirements for a subsea installation."
- "Use marine-search to compare two vessel types for pipelay in our water depth. Water depth: [value]."
- "Use marine-search to list the regulatory requirements for a lifting operation offshore."

**Project plan**
- "Use marine-project-plan to draft a development plan for [scope]. Inputs: [list]. Show gaps where inputs are missing."
- "Use marine-project-plan to build the risk register for the installation phase."

## Rules built into both skills

- No invented figures, clause numbers or sources. Unverified items are marked.
- Facts, assumptions, estimates and recommendations are kept separate.
- Project and field details are not included in web searches.
- Internal ADNOC documents take precedence over public sources when provided.

## Before relying on any output

Check the current edition of every standard and regulation, and confirm figures against the controlling project documents. The skills support the work; they do not replace engineering or regulatory sign-off.
