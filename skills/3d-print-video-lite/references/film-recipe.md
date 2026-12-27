# The film recipe

You write the renderer, run it hidden in the background and collect the finished file. The person sees only pictures and videos in the
chat. Nothing has to be installed: a Chrome or Edge browser does the drawing and encoding, and a small local helper in a language that is
already there, such as Python with its standard library, hands over the model and takes the video back. Colours, sizes and times are in
[settings](settings.md).

## How it fits together

- **The film file**: one HTML file with plain WebGL2 and a 2D canvas, no outside libraries. One canvas draws the product; the other puts
  background, product and text together. Everything comes from one function, `draw(t)`, which depends only on the time `t` in seconds. Frames
  for checking and the final video use the same function, so they match.
- **The helper** listens on 127.0.0.1 only, on a free port, serves the film file and the model, and accepts the result. It stops when the
  video has arrived, or after two minutes.
- **The browser** runs without a window and with its own temporary profile, so that the person's browser stays untouched. Close it
  and delete the profile afterwards. If the hidden browser has no WebGL2 or cannot write MP4, tell the person and ask before you use
  a visible window.
- Sizes: vertical 1080 × 1920, horizontal 1920 × 1080, always the full size inside, whatever the window is.
- With `t` in the address, for example `?t=3.2&f=h`, draw that single moment, for checking. Put the checked frames side by side on one
  large canvas and save that as the picture you show. A hidden browser makes its window at least 500
  points wide: take pictures of the canvas, not of a narrow window.

## Reading the STL

- Binary if the length equals 84 + 50 × the triangle count stored at byte 80 (little endian); otherwise read it as text and
  collect the numbers after every `vertex`. Do not trust the word `solid` at the start.
- Ignore the normals in the file. Compute them, and smooth them: average the normals of faces that share a point (round
  positions to 1/1000 of the size) and lie within 35 degrees of each other. Weight by area. This keeps edges sharp and
  curves smooth.
- Separate bodies: join triangles that share an edge, that is two points, and not just one; parts of a hinge often touch in a single
  point. Number the groups by the size of their bounding box, largest first.
- STL has Z up. Turn it so that Y is up, put the middle of the footprint at zero and the bottom at Y = 0, and scale so that
  the longest side is 2. Keep the original coordinates for the hinge positions and the scale for the layer height.
- Print for yourself, per body: number, size and position in millimetres of the file, and triangle count.

## Camera

- Perspective with a long lens: vertical field of view about 22 degrees. Wide lenses make products look like toys.
- Camera height: 12 to 16 degrees above the horizon for tall things, 26 to 30 for boxes, 50 to 60 for flat things lying down. It looks at a target point.
- For zoom 1, worked out for each view on its own, project the corners of the bounding box of all turned positions and choose the distance so that they fill 86 %
  of the free area, which is the frame without the text zones. A close-up divides that distance by the zoom.
- Shift the picture so that the product sits in the middle of the free area: in the vertical format under the title and above
  the button, in the horizontal one in the right 55 % with the texts on the left. During a close-up the free area is the whole frame.
  Blend this shift with the same curve as the camera.
- Ease between shots with `1 - (1 - x)^4`; ease the turn and the zoom together. Blend zoom in logarithmic steps.

## Light and plastic

Do all light in linear values and convert to sRGB at the end. Three lights fixed to the camera's world, not to the product:

- Key from the upper left front, direction (-0.6, 0.85, 0.95), slightly warm, strength about 0.8, with a shadow map.
- Sky and ground: from (0.30, 0.29, 0.30) below to (0.62, 0.64, 0.68) above, blended by the height of the normal, and 25 %
  darker close to the floor.
- Soft reflections: two large bright windows seen in the mirrored view direction, blurred for matte plastic. Multiply with a
  Fresnel term of 0.04 at the front, rising at the edges to 0.2 for matte and 0.7 for silk.

White plastic is never pure white: use at most 0.9 in linear light. Measure it: lit white walls should come out at 225 to 245 of 255. The lights add up
to more than 1 on purpose; bend values above 0.8 with `0.8 + 0.2 * (1 - exp(-(c - 0.8) / 0.2))` instead of cutting them off.

**Hollows.** Slots, holes and the inside of boxes must be darker, or they look painted on. Render 12 to 16 small depth maps from directions spread over
the sky, once for each position of moving parts, and darken the sky light by the share that is blocked, down to 35 %.

**Shadow.** One 2048 depth map from the key light. On the product, 16 samples in a small spiral with a slope-dependent
bias. On the floor, 48 samples of the same map in a wide spiral make the soft shadow. The contact shadow has to lie on every side, the lit one too: draw the
outline of what touches the floor on a small canvas, blur it three times (narrow, middle, wide), add the results up and lay them under the
product as a texture that turns with it. Fade the floor out towards its edge.
Draw the floor as transparent black over the background, never as a visible plane.

**Layer lines** say "3D-printed" at once. Bend the normal up and down with a sine of the printing height, amount 0.28, only on
walls and not on flat tops. Follow the original printing direction, also when a part moves. Real layers of 0.2 mm shimmer in
a phone video: double the line height until one line is at least 5 pixels tall,
blend between two steps while the camera moves, and fade the effect out where it gets finer than that (measure
with `fwidth`).

**Printing itself.** Cut the product at a rising height by discarding what lies above. Colour a thin band under the cut in
a brighter, warmer version of the plastic, and draw back faces in the cut colour, flat, so that it looks filled.

**Background.** A soft vertical gradient between two close tones, never grey by accident. Tone on tone for white plastic: from
#ffffff to #ecebe8.

## Moving parts

For each moving body: axis, a point on the hinge in file coordinates, start and end angle; or a sliding distance. Turn the
vertices and normals in the vertex shader, and use the same movement in the shadow pass. Open in 1.1 s with an ease in and
out, hold at least 0.8 s, close before the final. Take the bounding box over all positions, so that an open lid is never cut off.

## Text

- Draw it on the 2D canvas over the product. Fonts: use one the person has or a good system stack; wait for
  `document.fonts.ready`. Title weight 800, about 8.5 % of the frame width in vertical and 4.6 % in horizontal; benefit about
  half of that, weight 500; line height 1.1.
- Wrap by measured width, at most 80 % of the frame in vertical, centred, and 38 % in horizontal. Shrink until it fits; avoid a single short last word.
- Horizontal: left aligned from 6 %, and the block of title, benefit and button centred on the height.
- A benefit that is alone on the screen is a third larger than in the final picture.
- Vertical: title from 11 % of the height, middle of the button at 80 %. Keep the lowest 16 % and the right 10 % free, because the apps put their buttons there.
- The button is a pill in the accent colour. Text contrast at least 4.5 to 1.
- Enter: rise by 3 % of the height while fading, `1 - (1 - x)^3`. Titles move; the button only grows from 92 % to 100 %.

## Making the video file

Do not record the canvas in real time: `MediaRecorder` gives uneven steps and files whose length many players read wrongly. Draw and
encode every frame by its number instead; this is also faster.

- Frame `i` shows `draw(i / 30)`. After the end repeat the last picture for 0.4 s.
- Encode with WebCodecs: `VideoEncoder`, codec `avc1.640028`, 14 million bits per second, `avc: { format: 'avc' }`, a key frame every 60 frames,
  timestamps from the frame number. Wait while more than 4 frames are queued. Keep the `description` from the first `decoderConfig`: it is the
  content of the `avcC` box. If `isConfigSupported` refuses, use an installed Chrome or Edge instead of a bare Chromium.
- Put the frames into a plain MP4 yourself, all sizes known: `ftyp`, then `moov`, then one `mdat` with the frames in order. `moov` holds `mvhd` and one
  `trak` (`tkhd`, `mdia` with `mdhd`, `hdlr`, and `minf` with `vmhd`, `dinf`, `stbl`). In `stbl`: `stsd` with `avc1` and `avcC`, `stts` with a single entry
  (all frames, 1000 ticks each at a timescale of 30000), `stss` for the key frames, `stsc` with all frames in one chunk, `stsz`, `stco`. Build `moov`
  twice, because the chunk offset depends on its length. Check that timestamps rise; if they do not, set `latencyMode: 'realtime'`.
- Send the file to the helper, and the last frame as a cover picture. Name them after product and format, for example
  `spiral-vase-vertical.mp4`.
- Check the result: load the finished file into a `video` element in the hidden browser, from a blob address so that seeking works, compare
  `duration` with the plan, and look at three moments of it.

## Quality

Draw the product with multisampling at the size of the frame. Frames are encoded one by one, so a slow frame costs waiting time, not
smoothness: keep the full quality. Only if a whole film would take more than about five minutes, lower the number of shadow samples.
