# Find Audio Cuts

Find sound bites on a topic, from a specific speaker, or around an exact phrase. Request any length range, several ranges in one pass, or different lengths of the same passage. Get WAV or MP3 files from accessible media, or clickable YouTube timestamps when only captions are available.

## Use it

Give [SKILL.md](SKILL.md) to a compatible skills-enabled assistant. If skill installation is unavailable, attach the file in a chat that can access the media and run commands, and ask the assistant to follow it.

> From this interview, find two clips about the cost of home insurance that run 8–12 seconds each and one that runs 20–30 seconds. Export WAVs and include the speaker, start and end time, exact duration, and in/out cues.

> Find three 10–20 second moments about battery life in this YouTube video. Give me clickable timestamp links. I only need the picks.

## When a YouTube link only plays in the browser

The skill uses the link and captions to identify the requested passage. If the stream is unavailable for export, it searches for the same recording on the broadcaster's site, in the station's embedded player, or in the official podcast feed. It matches the words before transferring timestamps because another version may start at a different point or contain different edits. If no playable source can be exported, it returns verified timestamp picks when available.

## Always check edits before use

Play back every exported clip. Check the first word, every splice, and the full last word. Confirm the speaker, meaning, and runtime against the source. If a requested timestamp falls inside a word, tell the assistant whether you want exact timing or a clean boundary. For radio, also check that the script and cut fit your available airtime.

## Requirements

- No plugin or MCP server is required.
- For local transcription and export, use an environment with file and terminal access, Python, [FFmpeg and ffprobe](https://ffmpeg.org/download.html), and [faster-whisper](https://github.com/SYSTRAN/faster-whisper). Install faster-whisper in that environment with `python -m pip install faster-whisper`.
- The first transcription may download model weights. You can use a local model directory when offline.
- YouTube timestamp picks require accessible timed captions or a timestamped transcript. Exporting audio also requires an accessible media file you are authorized to use.

This repository contains instructions for an assistant. Run the example code from the skill inside the environment that has the media.
