# Finishing a video

Every finished video gets these. Ask the user only what the song's `video-notes.md` does not already say.

- **Captions:** an `.srt` made from `lyrics.txt`, and the line "Lyric subtitles are available in the captions menu." in
  the description. Look in the song folder first: one may already exist.
- **Credit line:** name the song generator in the description (Suno or YuE2, for example; ask which when the notes do
  not say).
- **Thumbnail**, when asked: put the title in empty space, such as the sky, clear of the character.
- **Face refine** for faces that rendered small and smeared: ComfyUI-H3-FaceRefine in the same ComfyUI, one pass per
  face, about 115 s each. It can change a singing mouth, so check the lip sync afterwards. A checkpoint change does not
  fix small faces.
- **Upscale and grade once, on the whole film**, after every scene is final. The Builder renders 1280x736, which YouTube
  shows as 720p. Topaz Video (Proteus v4 2x, 7-10 min) looked more natural than RTX VSR. Upscale to an exact multiple
  (2560x1472 or 3840x2208): 3840x2160 squashed every frame by about 2%. Topaz's own ffmpeg has no libx264, so encode with
  NVENC, and convert its 10-bit RGB output with `scale=out_color_matrix=bt709:out_range=tv,format=yuv420p` and
  `-profile:v main -tag:v hvc1`, or Windows plays it as a black screen. Check the pixel format and the sync of the
  upscaled file before calling it done.
- **Copies:** the final video in the song folder and wherever the user keeps finished videos, and the clips, the session
  file and the stitch in a durable folder.
