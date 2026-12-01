# competitor-ad-research

Research competitor ads in the Meta Ad Library: search all countries, rank by days live, download and watch the videos before quoting them, and record what each ad says and offers.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/competitor-ad-research ~/.claude/skills/competitor-ad-research
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- A browser for the Meta Ad Library (free, no ad account needed).
- To save and transcribe video ads: `yt-dlp` and `ffmpeg` (macOS: `brew install yt-dlp ffmpeg`) and Whisper (`pip install openai-whisper` in a virtual environment). You can skip these and watch the ads in the Library instead.

## First run

In Claude Code, ask: "research competitor ads for <your product> in <your country>". The skill asks for search phrases and known brands, then builds a table where every claim has an Ad Library ID.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

 echo "Read the rules in SKILL.md before letting Claude change a live ad account. Start with dry runs and check every change it reports.";; *) echo "Read the rules in SKILL.md and check what Claude produces before you use it.";; esac ) Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
