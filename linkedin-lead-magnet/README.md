# linkedin-lead-magnet

**Skill:** `linkedin-lead-magnet`  
**Category:** Social & LinkedIn

Speed up a video to match the LinkedIn lead magnet audio duration (~6.8s) and replace the audio track using ffmpeg. Outputs an MP4 optimized for LinkedIn lead magnet posts.

## Capabilities

- Measures source video duration via ffprobe
- Calculates precise speed multiplier to hit target audio length
- Re-encodes video with pitch-preserved speed adjustment
- Replaces audio with the LinkedIn LM speed audio track
- Outputs `_linkedin.mp4` with H.264 + AAC

## Prerequisites

- `ffmpeg` and `ffprobe` on PATH
- Reference audio at `/Users/saminyasar/Documents/augment-projects/random/linkedin LM speed audio.mp3`

## Trigger

Use when the user provides a video file and wants it processed for a LinkedIn lead magnet post.

## Full Skill

See [`linkedin-lead-magnet.md`](./linkedin-lead-magnet.md)
