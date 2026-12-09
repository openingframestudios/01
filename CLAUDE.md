# Opening Frame Studios (OFS)

OFS makes AI films, reels, ads and key art that look like real footage, mainly for cafés, real estate, luxury and D2C brands, often with realistic Indian characters.

## Every task goes through the router

- For any content, research, design, pitch or artifact work, invoke the `ofs-studio` skill first and follow its pipeline.
- Lead with the user's own OFS skills: `ofs-reel`, `ofs-cinematic-playbook`, `ofs-key-art`, `ofs-ad-factory`, `ofs-indian-characters`, `reel-breakdown`, `bang-motion`, `humanizer` (listed as `anthropic-skills:<name>` in Claude Code).
- Research uses live sources: vidIQ, `last30days`, Firecrawl or `agent-browser`, CreatorBerry once connected, and Windsor or Metricool for OFS's own numbers.
- Artifacts and pages: `frontend-design`, then `impeccable`, then `unslop`.
- Run `humanizer` last on anything a client or audience will read.

## Where the skills are

- `.claude/skills/`: the shelf, always in the skill list (the router plus a few core skills).
- `.agents/skills/`: a library of 840 more skills from the install list, kept out of the skill list so it does not crowd out the OFS skills. Find one through `.claude/skills/ofs-studio/library/INDEX.md`, then Read its `SKILL.md` and follow it.
- `skills-lock.json` pins every source. See `SKILLS.md` for updating, duplicates and security notes.

## Roast Room

- `/roast-room` puts a business decision to a council of 12 simulated advisors (Bezos, Hormozi, Buffett and others) and returns a scored verdict. `/roast-room ask <seat> ...` gets one advisor's view, `/roast-room board` changes the default board, and `/newroaster` adds an advisor. Advisors are agents in `.claude/agents/council-*.md`; the board is in `.claude/skills/roast-room/roster.json`.
- Its web room (localhost:4730 and its Download PDF button) is not installed here, so skip those lines of the skill. Point to `sessions/<date>-<decision>/verdict.md` instead, and offer a PDF through the `pdf` skill.
- This repo is public. Councils in `sessions/` hold real business numbers and `/newroaster` keeps full third-party transcripts in `build/`: both are git-ignored, so never commit them. Council files vanish with the cloud container, so offer to save the verdict to Google Drive.
- The seats are simulations. Never present a seat's words as the real person's unless it is a verbatim quote with a source id from its brain.
- Skip `/newroaster`'s portrait step. It sends a real person's photo to kie.ai to make their likeness, which needs documented consent, and the room that shows it is not installed.

## Cloud sessions

- Run on the `openingframestudios-01` environment. Its setup script installs `agent-browser`, `yt-dlp`, `rea-video` and `graphify`, and it allows the hosts that last30days and rea-video need.
- If those tools are missing, or Reddit and YouTube are blocked, the session is on `Default`. Tell the user, and offer to move the session and install the tools. `SKILLS.md` has the commands, the hosts and the known gaps.

## Rules

- Never invent metrics, trends or quotes. Every number needs a source link and a date; if a source is down, say so.
- Ask before spending credits, publishing, emailing or scheduling anything.
- Face swaps, voice clones and real likenesses only with documented consent.
- When the container blocks a site, use a connector (Firecrawl, vidIQ, CreatorBerry) or WebSearch and WebFetch instead.
