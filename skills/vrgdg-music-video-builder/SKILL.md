---
name: vrgdg-music-video-builder
description: Make or fix a lip-synced music video with the VRGDG Music Video Builder (comfyui-vrgamedevgirl) or VRGDG H3 Studio on vanilla ComfyUI with MiniMax H3. Use when the user asks for a music video or a story video from a song, names the Music Video Builder, H3 Studio, VRGDG or vrgamedevgirl, or reports faults in a Builder video such as a missed first syllable at a cut, a singer mouthing an instrumental break, a band member mouthing the lead, people walking into a shot, an instrument at the wrong size or height, glass or smoke artifacts, or the same performer or start still on screen too long. Covers scene prompts, start stills, performer rotation, checking cuts against the vocal stem, per-scene audio masks, driving the Builder, splitting scenes, verifying the stitch and finishing the video.
---

# VRGDG Music Video Builder

The Builder renders one clip per lyric line with the song locked in, then stitches them. Its stitch is exact. Its two weak
points are the ones you must cover: scene prompts and lyric timing. Write the prompts yourself and check every cut against
the vocal stem before rendering.

It comes two ways. Both render through a plain ComfyUI on port 8188 and keep the project in a
`vrgdg_builder_session.json`:

- **VRGDG H3 Studio**, a desktop app with a REST API on `http://127.0.0.1:8190/vrgdg/api/v1` and its projects in a
  `VRGDG-H3 Projects` folder under the user's Documents. It is the better choice for new videos, since every project then
  works the same way. Read `references/h3-studio.md`.
- **The browser Builder**, a page inside ComfyUI at `http://127.0.0.1:8188`, with its projects in ComfyUI's output
  folder. Read `references/builder-mechanics.md`.

Learned on two songs made with reference to video (October 2026) and five made with image to video from start stills in
H3 Studio (late October to November 2026), on an RTX 4070 Ti 12 GB with 32 GB of RAM. Times and settings below are from
that machine.

## Before you start

- Keep one folder per song: the song file, `lyrics.txt`, the style and negative prompts, the performer and location
  reference images, and a `video-notes.md` that records who sings backup, what the user settled by ear, and where the
  project and its clips live. Ask the user where that folder is and read `video-notes.md` first and add to it. Use
  `lyrics.txt` as the lyric source of truth (see the echo rule in `references/timing.md`), and copy the final video back
  into that folder when done.
- Needs the comfyui-vrgamedevgirl node pack (the Builder) and ComfyUI-KJNodes in a plain ComfyUI install, plus the
  MiniMax H3 models below.
- Use a plain ComfyUI server, not an app's bundled engine such as SimpliGen's. Ask the user to start it in their own
  terminal with `--lowvram` and a known `--output-directory` (a server started by the agent may be stopped when the
  agent's session ends), for example:
  `python main.py --listen 127.0.0.1 --port 8188 --disable-auto-launch --lowvram --output-directory <output folder>`
  It is ready when it prints `To see the GUI go to: http://127.0.0.1:8188`. To restart it (after a node install, say),
  ask the user first, stop every python process running that `main.py` (ComfyUI runs two) and confirm port 8188 is
  closed before starting it again.
- Check nothing else is generating on the same GPU. Two H3 jobs at once starve 32 GB of RAM.
- Render settings live in each project (`minimax_h3_settings` in the session file). Start a new project from one of these,
  and check its model and LoRA are in a ComfyUI model folder first:
  - Two newer setups, one for quality and one for speed. Neither had been used for a whole Builder video yet: render one
    test scene and show the user before a batch.
    - High quality: PRISM DMAD PDMD (OliviaRossi's merge of Singularity v2 and 10Eros Max, distillation built in),
      `PRISM_DMAD_PDMD_w6a8_g32.safetensors` or the int8 `PRISM_DMAD_PDMD_int8.safetensors`. No LoRA, 8 steps,
      euler/simple, shift 12/3; the w6a8 file loads through the plain UNETLoader. It lights a "dark aisle" bright blue and
      adds a ceiling grid and an exit sign unless the ceiling and far end are written out (plain black ceiling, far end
      falling into darkness). Not the similarly named Hybrid DMAD PDMD, a different model.
    - Fast: pi-H3, the fl2va base plus `pi_h3_2step_dwd_adapter_int8_convrot` (2 steps; there is a 4-step adapter too),
      through ComfyUI-piFlow v1.4.0 (`pi-Flow Scheduler`, `DWD Decode`). Image to video only, no reference to video.
      Keep Sol attention off it for small faces, which it smears.
  - Image to video (H3 Studio, start stills): `minimax_h3_fl2va_pruned_int8_convrot`, the fl2v turbo 4-step LoRA at 1.0,
    euler/simple, 4 steps, single pass, 0.9 MP (output 1280x736). For instrumental cutaways DaSiWa v4
    (`DasiwaMinimaxH3_dasiwaHybridV4Turbo_int8`, 4 steps, no LoRA) looked more like real playing. Keep it off sung
    close-ups and small faces: it arcs the camera, walks people in behind the singer, ignores camera wording, and some
    seeds stutter (re-seed and keep the steadiest take).
  - Reference to video: `minimax_h3_ref2va_pruned_int8_convrot`, the TaoMate 3-step LoRA at 1.0, euler/simple, 3 steps,
    0.9 MP, text encoder `qwen3vl_32b_minimax_h3_nvfp4_awq`, video VAE fp16, audio VAE fp32. Below 0.9 MP small faces
    distort.
- Budget: image to video about 1-3 min per clip (75 scenes took 2.5-3 h). Reference to video about 2.5 min per 5 s scene,
  10 min for 7.8 s and 17-21 min for 12 s. Keep scenes under about 6.5 s.

## Workflow

1. **Time the lyrics.** Force-align `lyrics.txt` to the vocal stem (`references/timing.md`). The browser Builder's
   wizard can transcribe instead (needs `demucs`, `stable-ts`, `openai-whisper` in the ComfyUI venv); H3 Studio has no
   wizard.
2. **Check timing before any render.** Run `scripts/vocal_cut_strip.py`. Fix what it flags and show the user the list.
   The user's ear decides every boundary. Read `references/timing.md`.
3. **Plan the shot list.** Pick a shot type for every scene from the table in `references/prompts.md` (close-up,
   medium, solo cutaway, two-shot, three-shot, over-the-shoulder, short full-band wide, instrument detail, empty room),
   keep every face that matters at about 90 px or taller, apply the rotation rules below, and show the user the
   scene-by-scene list of shot type and performers before rendering.
4. **Write every scene prompt yourself**, into the session file. Do not use the local LLM runner. Read
   `references/prompts.md` first; it has the template, the wording that worked and the fault table.
5. **Render** the batch. Read `references/h3-studio.md` or `references/builder-mechanics.md` before touching the app,
   the page or the session file.
6. **Look at every clip** with `scripts/contact_sheet.py` and compare each with its start still or references (see What
   to check). Expect about one scene in five to need a second take on a quiet song, and a third or fourth on a loud,
   distorted one (24 of 69 after the first pass on one song). Change the prompt, the scene audio, the still or the seed
   before re-rendering: the same prompt, seed and inputs give the same take again (pixel-identical in one test). The
   seed is project-wide, so a still used for several scenes needs a different seed for each use.
7. **Stitch** in the Builder (Stitch Preview in the browser Builder, the stitch route in H3 Studio), never with a plain
   ffmpeg join, then run `scripts/check_stitch.py` on that file. Send nothing that fails it.
8. **Finish** with `references/finishing.md`: captions, description, thumbnail, face refine, upscale, and the copies.

## Performer rules

- Never more than two scenes in a row on one performer. Separate takes never match, so the cut jumps; a different
  performer hides it.
- Bring every band member back several times, as no-lip-sync cutaways over sung lines.
- A cutaway shows the musician playing for the whole shot, above all where that instrument drives the song. No flourish
  that takes a hand off the instrument.
- Who to cut to: the six-stem Demucs model (`htdemucs_6s`) shows WHEN the voice, drums, bass or "something melodic" is
  carrying a stretch, to the half second. It does NOT tell guitar from keyboards on electronic songs (2 of 4 stretches
  right against the ear in one test). A working rule: a melodic stretch with no clear guitar is probably the keyboards.
  Ask the user by timestamp when it matters, and record the answer in the song's `video-notes.md`.
- Two singer shots in a row: different framing and location, motion in the same direction.
- An instrumental break gets the instrument that plays it. Ask the user which one; you cannot hear it.
- Who sings is the user's call. Never take it from the style prompt: one that excluded a male lead still got a male
  verse, and a style file saying "baritone" was a woman. Pitch on the vocal stem separates a low male voice from a female one
  (`librosa.yin` at 1 s windows: about 110-130 Hz against 220-390 Hz); ask the user when it matters. A band member who
  sings lead lines gets a microphone on a stand added in the prompt.

## What to check on every clip

1. Instrument against the body: where it sits (keyboard at waist, not collarbone) and its size (drum kit against torso).
   Check this first.
2. Is the performer playing or singing from the first frame to the last?
3. Sung scenes: the first second. The mouth should start closed and open into the line.
4. Extra objects and people: anyone who is not in the start still or the references (a player behind the subject, a
   crowd walking in), text on screens, smoke or glass in front of a face, a dark shape crossing the frame. Three frames
   per scene miss these, so look at 8-10 frames across each clip, and at every 4th frame where something moves behind the
   subject. A microphone on a stand beside a band member who sings backup is NOT a fault (see Backing vocals in
   `references/prompts.md`).
5. Faces at native pixels before saying anything about identity.

## Sparks, streaks and glassy smoke that survive retakes

On one song six scenes over loud, distorted passages kept white sparks or glass streaks through four takes, two
locations and three wordings. A same-seed, same-prompt control showed the cause: the locked song slice. With silence in
place of the song, the affected cutaways all came out clean.

A camera move can cause it too: an arc that swings a bright, misty background into frame hazes the subject whatever the
audio, and a slow push-in from the front with a dark background behind the singer fixed it. Small flare-like swirls and
a glow on the singer can look right, so show them to the user before fixing.

- Give each scene only the audio it needs, with the Builder's Audio Mask: a sung scene hears the vocals only, a cutaway
  hears only its own instrument (it then plays from the first frame and moves more than over silence), and a cutaway that
  must stay still mutes every stem. The mask also stops a band member mouthing the lead. The finished clip gets the full
  song back. Routes, and the workaround when the split fails: `references/h3-studio.md`, Audio Mask.
- H3 Studio ignores a scene's `custom_audio_path` at render and cuts the full song, so use the mask there. In the browser
  Builder, scene > Audio > Open Scene Audio Options > "Use Silence For This Scene" gives a silent take: make the silence
  slightly longer than the scene (the button's 2-decimal duration fails a 6.2917 s scene in 0 s with "extends beyond the
  available source audio"), clear the scene audio again after the render, and lay the song back before the stitch.
- Laying the song back: cut it from the song WAV at the scene's start for the clip's length. Do NOT copy it from the
  "previous take" path: after a re-render that path holds the new silent clip.
- Never write "no sparks, no smoke" into the prompt: naming the fault produced literal showers of sparks.
- After any batch, read the newest `render_logs\*.txt` Status line (PARTIAL means a scene failed) and check clip
  modified times before judging clips.

## Reporting

- Say what you checked on stills only. Lip sync and whether a shot fits the music are for the user to judge.
- You cannot hear the song. A vocal-stem strip shows where singing is, not what is sung or whether it is a scream.
- Give times as the user sees them in the video (m:ss), with the scene number.
- After a stitch, state the audio lag and the worst scene offset from `check_stitch.py`.

## Files

Run the scripts with the ComfyUI venv's Python, which has `av`, `cv2` and `numpy`.

- `references/prompts.md` - prompt shapes for reference and image to video, template, wording, start stills, face-size
  table, shot types, fault table, rules for scripted edits.
- `references/timing.md` - lyric timing, what goes wrong with cuts, and how to move or split them.
- `references/h3-studio.md` - H3 Studio's API, start stills, Audio Mask, Speaking mode, where the files are.
- `references/builder-mechanics.md` - driving the browser Builder page, session file fields, renumbering traps.
- `references/finishing.md` - captions, credit, thumbnail, face refine, upscale, copies.
- `references/split_scene_example.py` - worked example of splitting a rendered scene in three.
- `scripts/vocal_cut_strip.py` - vocal energy around every cut.
- `scripts/contact_sheet.py` - three frames per scene.
- `scripts/check_stitch.py` - stitch length, audio lag, per-scene start frame.
