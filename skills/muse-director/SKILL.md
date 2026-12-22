---
name: muse-director
description: Direct a video with Meta Muse at muse.ai, from a short brief to a reviewed local edit. Use for Muse video requests, shot planning, generating clips, assembling narration and revising a cut. Planning alone never starts a render.
---

# Muse Director

Use a signed-in Muse browser and a page automation tool for production. The reference route uses ego-browser. Local editing uses FFmpeg or equivalent.

Work in the user's language. Keep project files relative to the chosen project, separate from this skill. Only produce media on a production request.

## Direct the cut

1. Give the job an ID. Record its audience, visual hook, output shape, duration, language, voice, deliverables and constraints in notes/<id>.md. Check for an earlier version before submitting. Use the approved brief and only the media intended for this job.
2. For narrated work, time one coherent voice track. Plan picture changes to the read and leave pauses for the strongest visuals. Keep names, UI and typography out of generated backgrounds. Use authentic application footage for product claims and exclude personal details.
3. Break the brief into shots that fit the available generator. Specify one main action per shot, camera path, lens, lighting, subject continuity, orientation and edit handles. Request clean plates without titles or dialogue, individually or as a reel with hard cuts. Do not assume an account's duration limit. Ask for a playable attachment, not just a description.
4. For browser production follow [the browser procedure](references/browser.md). Prefer independent page tools over foreground input. Use a documented official integration only when it supports the requested operation. Keep planning available if the integration is absent.
5. Inspect downloaded frames before selecting takes. Track shortcomings by timecode. Request bounded changes within the user's scope. For a repeated failure, preserve good takes and solve transitions, timing and labels in the edit.
6. Assemble on one timeline with one narrator and a consistent mix. Preserve natural pauses, duck music under speech, and add subtitles within platform-safe margins. Save a fresh version under outputs/<id>/. Keep source and intermediate material private.
7. Decode the export, check orientation, duration, frames at cuts, last frame, audio presence and peaks. Check the hook, pace, continuity, spelling and actual product claims against the brief. Report unverified checks, substitutions and the output path. Publishing is a separate user decision.
