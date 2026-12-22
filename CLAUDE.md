# Brand Studio

Reed's AI video ads for his brands, made by hand: one chat per ad, working with him from a script to a finished cut.
Only Reed makes ads; there are no editors. The site in this repo is sidelined (Reed, 29 Nov 2026: "There are no editors making ads, only me. so if the site is clutter, or speed reducing, token using, lets sideline it.").

- **Making an ad:** `.context/baselines/README.md` in the skopje workspace, the style's start file it names, and `docs/next/working-a-video.md` (how any video is worked with him). Nothing under `ops/` is about making an ad, except the hard rules below.
- **The tools, the start files, shared memory, the spend records:** kept by one chat; its state is `.context/SITE-HANDOFF.md` in the skopje workspace.
- **Where things are made:** clips, sheets, pictures and songs go straight to Revana from the tools (since 30 Nov 2026; KIE is no longer used); voices, reads and narration are ElevenLabs through Revana too (since 16 Dec 2026; nothing calls ElevenLabs on Reed's own plan). Each Revana charge is written by brand to `.context/direct-spend.jsonl` in the skopje workspace.
- **The site** (`server/`, `web/`) stays up because HeyGen clips go through it and it stores the tools' pictures and voice samples. No new work on it unless Reed asks. Its mission, rules and roles are `ops/MISSION.md`, `ops/DECISIONS.md`, `ops/AGENTS.md` and `ops/NEXT.md`: read them only for work on the site itself. How it was left: `.context/SITE-PARKED.md` in the skopje workspace.
- Never read `ops/LOG.md` or `ops/SPEND.md` whole: tail or grep them.

## Hard rules
- Keys never go in code, commits, logs or chat. They live in `.env.local` files and on the server.
- No paid call without Reed's yes for that piece of work. Before his yes, only casting pictures, recorded voice samples and watching his reference, up to $1 together. Log every paid call in `ops/SPEND.md`, as its own PR into `next` (the only branch).
- Nothing that restarts the site is merged while a chat is filming. Only the chat that keeps the tools merges anything but a spend row.
- Keep it small. Prefer deleting to adding.
- Plain language in anything Reed reads.
