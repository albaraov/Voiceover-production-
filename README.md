# Voiceover-production-
An AI-generated video with a voiceover created in ElevenLabs.
# Beyond the Reflection

A short AI-generated film with an ElevenLabs voiceover. This repo has the final video and the notes from fixing its audio: what was wrong with the first mix, what I changed, and how it sounds before and after.

[![Beyond the Reflection preview](media/preview.gif)](media/beyond-the-reflection.mp4)

▶ **[Watch the full video with sound](media/beyond-the-reflection.mp4)** (the preview above is silent)

---

## Before and after

Same piece, same length. Use headphones, then try it on a phone speaker.

| | Listen | Loudness | True peak |
| --- | --- | --- | --- |
| **Before** | [before.mp3](audio/before.mp3) | -17.8 LUFS | -1.1 dBTP |
| **After** | [after.mp3](audio/after.mp3) | -14.1 LUFS | -1.4 dBTP |

The first version had no clipping and no background noise, but it played about 4 dB quieter than most things on YouTube, and a lot of low-end energy was eating headroom without being audible on small speakers. The fix was small and the difference is easy to hear.

## What I measured

| | Before | After |
| --- | --- | --- |
| Integrated loudness | -17.8 LUFS | -14.1 LUFS |
| True peak | -1.1 dBTP | -1.4 dBTP |
| Loudness range | 15.7 LU | 12.9 LU |
| Sub-bass under 35 Hz | present | removed |
| Format | 44.1 kHz, AAC 128 kbps | 48 kHz, AAC 192 kbps |

Numbers come from FFmpeg (`ebur128` and `astats`). The target was -14 LUFS, which is what YouTube normalizes to. It turns louder videos down but doesn't turn quieter ones up.

## What I changed

1. High-pass filter at 35 Hz to cut sub-bass nobody can hear on normal speakers and get headroom back.
2. Loudness normalization to -14 LUFS with a -1.5 dBTP ceiling, using a two-pass measurement.
3. Resampled to 48 kHz and encoded to AAC at 192 kbps.
4. Measured the final file again to check the numbers.

The video stream was copied as is. Only the audio was reprocessed.

```bash
ffmpeg -i input.mp4 -map 0:v -map 0:a -c:v copy \
  -af "highpass=f=35:poles=2,loudnorm=I=-14:TP=-1.5:LRA=11:measured_I=-17.95:measured_TP=-1.71:measured_LRA=15.60:measured_thresh=-29.25:offset=0.38,aresample=48000" \
  -c:a aac -b:a 192k output.mp4
```

## How it was made

| Stage | Tool |
| --- | --- |
| Visuals | [AI video tool] |
| Voiceover | [ElevenLabs](https://elevenlabs.io) ([voice name or type]) |
| Audio analysis and processing | FFmpeg |

## Files

```
README.md
media/beyond-the-reflection.mp4   final video with the new audio
media/preview.gif                 silent preview for this page
audio/before.mp3                  original audio
audio/after.mp3                   processed audio
```

## Contact

[Your name] · [email] · [LinkedIn]
