# Muse Director

[中文指南](README.zh-CN.md)

An unofficial Agent Skill for directing short films with [Meta Muse](https://muse.ai/). The agent plans shots, runs the browser session, checks the returned clips and coordinates a local edit. The skill contains instructions and a browser procedure. Models, editors and account access come from the host environment.

## Try the first release

1. Install the folder [skills/muse-director](skills/muse-director) in your agent's skills directory. For Codex the user directory is `~/.codex/skills/`. Open a new chat in your media project.
2. Sign in to Muse in ego and give the agent access to the ego-browser skill and the local media tools you intend to use. Check that your account can generate video.
3. Ask for a connection check first. “Use $muse-director to check that Muse is signed in and the editor is available. Do not send anything.”
4. Describe one film. “Use $muse-director to make a 12-second portrait clip of a camera iris opening at dawn. No speech. Use only my included quota. Save locally.”

## Scope of v0.1

Tested on Windows with Codex and ego-browser. The first production used two Muse MP4 deliveries and a local FFmpeg edit. Other agent hosts, browser backends and operating systems remain untested. The user supplies the voice, music or generation tools required by each brief. Media generation can consume account quota.

Keep project media, private notes, login data and browser recordings outside the skill folder. Review the result and your usage rights before publishing.
