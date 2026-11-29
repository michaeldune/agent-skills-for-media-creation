# Driving VRGDG H3 Studio

H3 Studio is a desktop app that runs the Builder's front end with its own backend and renders through a plain ComfyUI on
8188. Its window and `http://127.0.0.1:8190/` show the same Builder. It has no Wizard button. It updates only when
someone clicks Menu > Check for Updates (never during a job), so before a new video compare its version (the MCP
`initialize` reply, or the exe's version) with the latest release at `github.com/nvmax/VideoBuilderH3`; one install sat
nine releases behind. A release can need a newer comfyui-vrgamedevgirl pack (0.1.34 wants 10.0.11), so update the pack
and restart ComfyUI with it.

## The one rule

One writer per project. A Builder window or tab left open on a project saves its own state over API edits, so close it
before editing through the API, and open a project in only one of the browser Builder and H3 Studio at a time. Back up
`vrgdg_builder_session.json` before any edit and write it atomically (a temp file, then rename).

## API

- REST at `http://127.0.0.1:8190/vrgdg/api/v1`, project routes under `/projects/{pid}`. The same API answers on 8188 for
  the browser Builder's projects (`/vrgdg/api/v1/projects/<project>`).
- The `vrgdg-h3-studio` MCP server (`http://127.0.0.1:8190/mcp`) often fails to connect; REST does the same work. Through
  MCP the app sees only its default projects folder (`VRGDG-H3 Projects` under the user's Documents).
- Render one scene: `POST /projects/{pid}/scenes/{sid}/video/render` with `{"mode":"minimax_h3"}`. The first render after
  ComfyUI starts waits for the model load and can outlast a 600 s wait.
- Settings: `PATCH /projects/{pid}/settings` with `{"minimax_h3":{...}}`. A project created with `template_from` does not
  copy the MiniMax settings, so patch them after creating it.
- Stitch: `POST /projects/{pid}/stitch` with `{"audio":"project","output_prefix":"...","scene_ids":[...]}` writes
  `<project>\<prefix>.mp4` and adds `_2` when that name exists. Check the file's modified time before running
  `check_stitch.py` on it.
- A scene's prompt is in its `minimax_h3_prompt` field.

## Start stills

A scene in `image_to_video` renders from `image_history[image_history_index]` first, then the approved image, then
`custom_image_path`. `PUT /scenes/{sid}/image` sets only `custom_image_path` and `image/approve` sets the approved image,
so after a timeline replace or a re-time a scene can keep rendering an old preview (35 of 89 scenes did on one song). To
set a scene's still, `POST /scenes/{sid}/image/from-video-frame` with a 2-frame lossless clip inside the project's
`still_clips\` folder, confirm with `POST /projects/{pid}/video/graph`, and compare each test clip's first frame with its
still.

## Audio Mask

The pack's routes `/vrgdg/music_builder/audio_mask/state`, `/separate` and `/render` take `project_folder`, `scene_id` and
per stem `mute`, `mask`, `regions` and `db`. `render` builds `masked_mix.wav`; then set `segment.audio_mask.enabled` to
true with those stems in the session file (there is no API field). The scene renders hearing the mask and the finished
clip gets the song back.

When `/separate` starts failing with HTTP 400 "Inference tensors do not track version counter" (and `render` then says
"Split this scene's audio into stems first"), cut vocals, drums, bass and other WAVs for the scene from a full-song demucs
split into `audio_masks/<scene id>/`, check them against that folder's `original.wav` (correlation about 1, lag 0), and
add the `separation` block the Builder writes to `mask.json`. Keep a full-song demucs split in the song's work folder for
this.

H3 Studio turns Auto stems on for old projects, which queues a stem job per scene. Switch it off at the top of the session
file first when you do not want that.

## Speaking mode (dialogue scenes)

Session `video_type: "speaking"` is set only from the Builder's Video Type dropdown. Attach each line with
`PATCH /scenes/{sid}/audio-settings` (`audio_data` base64 plus silence before and after), and pass `audio_path` = the
project's full-timeline dialogue mix from `project_audio\clip_edits\` in the render body, or the render fails with
"MiniMax H3 source audio path is empty". In PowerShell, an `If-Match` header holding a plain integer needs
`-SkipHeaderValidation`.

## Where the files are

- Final clips: `<project>\rendered_scene_videos\video_NNNN-audio.mp4`. A running re-render leaves temp files beside them,
  so glob `video_[0-9][0-9][0-9][0-9]-audio.mp4`.
- Raw renders: `<ComfyUI output folder>\VRGDG_MiniMaxH3\<project>_<hash>\scene_NNNN\`. The Builder trims the end of the
  raw output (13 frames off a 2.50 s scene) and re-encodes it.
- Record both in the song's `video-notes.md` and tell the user where they are.
