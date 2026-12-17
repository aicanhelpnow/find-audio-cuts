---
name: find-audio-cuts
description: Find, verify, and export short audio clips about a requested topic from an interview, podcast, meeting, recording, or YouTube video. Use for sound bites, clips by speaker or quote, clips in one or several duration ranges, WAV or MP3 exports, and timestamp-only selections.
---

# Find Audio Cuts

## Interpret the request

- Use the supplied source, subject, speaker or quote constraints, number of cuts, and length ranges. Treat duration limits as inclusive. Keep separate quotas separate, such as two cuts at 8–12 seconds and one at 20–30 seconds. When a range is unspecified, choose it to suit the stated use and say what you chose. For a brief request with no length or count, default to two 10–20 second cuts. Default to WAV when exporting.
- If asked for a specific phrase, find that wording and check the surrounding passage. If asked for a topic, find passages that directly address it, including paraphrases and relevant terms. Treat a mention of a topic as weaker evidence than a self-contained statement about it.
- Confirm unknown speakers from introductions, labels, or audio when possible. Mark uncertain attribution. If the request is ambiguous in a way that would materially change the output, ask a focused question. Otherwise make reversible choices and proceed.

## Read the source

- Work from the uploaded file or another authorized source. Use an existing timestamped transcript for discovery when available. Compare it against the recording before treating the words or edit points as exact.
- For YouTube, accept watch, Shorts, or share URLs. Obtain accessible captions or use a timestamped transcript supplied by the user. Titles, descriptions, and snippets can identify the video, but cannot substitute for timed evidence. With captions only, give approximate ranges and a link per pick, such as `https://www.youtube.com/watch?v=VIDEO_ID&t=83s`, with the real video ID and the start rounded down to a whole second. Return these picks even if no WAV export is possible. To export from a link, use authorized media that the environment can access, such as a matching file supplied by the user. Do not bypass access controls or download restrictions. Confirm that the file matches the linked version before reusing timings. If links and captions are inaccessible, ask for a recording or timestamped transcript.
- For local transcription and export, use Python with `faster-whisper`, plus `ffmpeg` and `ffprobe`. No plugin or MCP is required. Check the environment first. Install missing dependencies only where the environment permits it. Prefer on-device or in-workspace transcription for private recordings. If neither transcription nor media tools are available, give only results supported by the material you can access. Never claim an export happened if it didn't.
- Start with `tiny.en` for clear English speech. Use a multilingual or larger model when needed and available. First use may download model weights. A local model directory works offline. Decode a 16 kHz mono copy for recognition and retain the original for export. Example for a Python environment with NumPy and faster-whisper:

  ```python
  import subprocess
  import sys
  import numpy as np
  from faster_whisper import WhisperModel

  source_path = sys.argv[1]
  model_name = sys.argv[2] if len(sys.argv) > 2 else "tiny.en"
  audio = subprocess.check_output([
      "ffmpeg", "-v", "error", "-i", source_path,
      "-map", "0:a:0", "-ac", "1", "-ar", "16000", "-f", "f32le", "pipe:1",
  ])
  model = WhisperModel(model_name, device="cpu", compute_type="int8")
  segments, _ = model.transcribe(np.frombuffer(audio, dtype="<f4"), word_timestamps=True)
  for segment in segments:
      for word in segment.words or []:
          print(f"{word.start:.2f}\t{word.end:.2f}\t{word.word.strip()}")
  ```

  Select the relevant track if it is not the first. For long recordings, transcribe sequential windows with slight overlap if needed to fit memory. Add each window's offset to its timestamps and deduplicate overlapping words.

## Select and cut

1. Read enough of the surrounding conversation to preserve the meaning. Prefer complete thoughts with clear starts and ends. Keep qualifications, speaker changes, and negation in context. Rank direct relevance first, then clarity and audio quality. Prefer distinct clips and limit overlap unless the user asks for several lengths of the same passage.
2. For each requested range, choose a continuous excerpt that fits and check the spoken opening and closing. Shift cuts to natural pauses when possible and allow a short boundary cushion within the limit. Never stretch, pad, truncate a word, or remove qualifying context just to meet a quota. If the source can't provide enough valid cuts, return the verified matches and report the shortfall. Label any out-of-range optional pick separately.
3. Export from the original media. Choose the actual dialogue track. Use PCM 16-bit for WAV by default, preserving sample rate and channel layout unless the user specifies otherwise. For MP3, use `-c:a libmp3lame -q:a 2` in place of `-c:a pcm_s16le` and name the output with an `.mp3` extension. Keep the source file intact. Use new output names. Example for WAV:

   ```bash
   ffmpeg -v error -n -ss "$start_sec" -i "$source_file" -t "$duration_sec" \
     -map 0:a:0 -vn -c:a pcm_s16le "$output_wav"
   ffprobe -v error -show_entries format=duration:stream=codec_name,sample_rate,channels \
     -of compact "$output_wav"
   ```

4. Check the exported file exists, decodes, and fits its assigned range. Listen to boundaries when possible. Otherwise re-transcribe the export to check the cues and inspect the nearby waveform or silence. For formats with encoder padding, use the WAV version if a strict duration limit cannot otherwise be reliably met and the user can accept WAV. State when picks are based only on captions.

## Deliver

- For each clip, give a short title, the matched topic or speaker, the requested duration range, source start and end, measured duration (or estimated duration for caption picks), and short verbatim in/out cues when verifiable. Include the download or timestamp link. Group by range when the request has multiple ranges.
- Report any unmatched requirements. If no file was exported, make clear which links are source timestamps.
- If asked to write copy around a cut, fit the spoken introduction and tag into the time remaining after the cut. Keep the claims attributed and avoid repeating the sound bite in full.
