Chroma key the green screen out of this video using ffmpeg.

Use the green background color as the key color. Sample the actual green from the video first instead of assuming pure #00FF00, because compressed greenscreen footage often varies.

Use an ffmpeg pipeline similar to:

ffmpeg -i input.mp4 \
  -vf "colorkey=0xKEYCOLOR:0.10:0.04,despill=type=green:mix=0.15:green=-0.2,format=yuva420p" \
  -an -c:v libvpx-vp9 -pix_fmt yuva420p \
  -auto-alt-ref 0 -crf 18 -b:v 0 \
  output.webm

Important:
- Replace KEYCOLOR with the sampled green, for example 0x008c45 or 0x00ff00.
- Start with similarity around 0.08-0.13.
- Start with blend around 0.03-0.05.
- Use mild despill only. Too much despill can drain the subject’s colors.
- Keep `format=yuva420p` and `-pix_fmt yuva420p` for alpha.
- Use `-auto-alt-ref 0` to avoid VP9 alpha export errors.
- Use `-crf 18` or lower for good quality.
- Keep original resolution and frame rate unless resizing is intentional.
- Do not add a poster frame if this will be used in-browser and should avoid static-image flash.

Check the result over a light or checkerboard background:
- No green halo around the subject.
- No holes inside the subject.
- No missing dark outlines.
- No washed-out colors from aggressive despill.
- No leftover green border around the canvas.

If green remains around edges:
- Increase similarity slightly, for example `0.10` to `0.12`.
- Increase blend slightly, for example `0.04` to `0.05`.

If the subject loses detail or color:
- Lower similarity.
- Lower despill mix.
- Avoid aggressive despill settings.
