# Cash-Dolby-Sound

[简体中文](README.zh-CN.md) · [Copy the full prompt in Chinese](Cash-Dolby-Sound.md) · [MIT](LICENSE)

Give a video a new soundtrack from scratch. The prompt asks Codex to watch the silent picture, direct original sound with OpenAI Sound, place moving sources, and deliver a headphone mix. It also requests an ADM master and two experimental E-AC-3 JOC encodes for comparison.

## Try it

1. Upload a video you have permission to edit. **All original audio, including dialogue, will be removed from the working copy.** Keep your source file.
2. Open [Cash-Dolby-Sound.md](Cash-Dolby-Sound.md). Copy the entire text block into a Codex session with video access, Sound, file output and a command line. You can append “Return the reports in English.”
3. Play **Binaural.mp4** with ordinary headphones. Turn off additional spatial effects for the first listen. Open **QC.md** to check which files were created and how the mix was rendered.

This repository contains a prompt and documentation. The agent needs to build and run the processing steps in your session. A phone can start the task if the connected runtime has these capabilities. The reference run used Linux. Logic Pro and a separately purchased encoder are unnecessary for this route. Account access, usage limits and compute costs still apply.

## What to expect

| Output | What to use it for |
| --- | --- |
| Binaural.mp4 / .wav | Two-channel headphone playback with spatial cues baked in |
| Master-ADM.wav | Uncompressed bed, objects and their metadata for further work |
| JOC.mov / Atmos-Strict.mov | Experimental compatibility and strict-signalling variants for decoder testing |
| Events.zip / CueSheet.csv / ObjectMap.csv / QC.md | Revising the mix, checking sync and reviewing evidence |

If encoding fails, the prompt asks for the best available preview and a report of what failed. Keep the original MOV for testing. A social platform may transcode the audio.

## One sound per track

Each occurrence gets its own ID, timeline track and WAV. Three steps with separate impact, scuff and bass layers yield nine editable tracks. You can mute only the second scuff and keep the footfall and wind. Continuous sources stay separate, even when they overlap.

Open the extracted project with its media folders intact, or spot each WAV to its BWF timestamp. The cue sheet lists sample offsets. Reverb and delay returns have their own files linked to the source. The ADM encoding copy can reuse object slots without merging the original tracks. The example below predates this editing rule.

A prompt cannot guarantee isolation. The agent should regenerate contaminated takes, flag unresolved recordings separately and disclose any missing listening checks.

## What we checked

One 90-second project used a 48 kHz, 24-bit ADM master with a 7.1.2 bed and 15 object tracks. [JOCForge](https://github.com/chyinan/JOCForge) 1.2.1 encoded two versions. [OpenJOC](https://github.com/chyinan/OpenJOC) 0.23.0 detected dynamic metadata, admitted 2,813 of 2,813 access units in each file and rendered both to 7.1.4.

| Variant | OpenJOC compatibility | OpenJOC ETSI strict | MediaInfo 25.04 |
| --- | --- | --- | --- |
| Default flat7x | Pass | Fail | Dolby Digital Plus with Dolby Atmos |
| flat7x with --etsi-strict | Pass | Pass | Dolby Digital Plus |

The two tools answer different questions. A player label alone cannot establish conformance. OpenJOC marked its spatial rendering as experimental and semantic binding as unresolved. These results describe one project. We have no Dolby certification or Apple hardware playback test for these files.

## License

[MIT](LICENSE) covers the prompt and documentation. Third-party tools, services, data and media retain their own terms. Cash-Dolby-Sound is an independent project, unaffiliated with Dolby Laboratories. Dolby and Dolby Atmos are trademarks of Dolby Laboratories.
