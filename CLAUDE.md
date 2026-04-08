# Video to Animation Spec

When given a video recording of an animation (screen recording, prototype, motion comp, etc.), follow this workflow to produce a detailed, reproducible animation specification.

## Prerequisites

- `ffmpeg` and `ffprobe` must be installed (e.g. `brew install ffmpeg`)

## Workflow

### Step 1: Inspect the video

Run `ffprobe` to get metadata:

```sh
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,duration,r_frame_rate,nb_frames \
  -of default=noprint_wrappers=1 <video_file>
```

Record: resolution, frame rate, duration, total frame count.

### Step 2: Extract frames

Create a `frames/` directory and extract JPGs. Use these rules to pick the right extraction rate:

| Video duration | Extract at | Reason |
|---|---|---|
| < 2s | 15 fps | Short — need fine detail |
| 2–5s | 10 fps | Good balance of coverage and count |
| 5–15s | 5 fps | Keeps frame count manageable |
| > 15s | 2–3 fps | Avoid hundreds of frames |

```sh
mkdir -p frames
ffmpeg -i <video_file> -vf "fps=<rate>,scale=<width/2>:-1" -q:v 2 frames/frame_%03d.jpg
```

Scale down to half resolution to keep file sizes reasonable. Use `-q:v 2` for good quality.

### Step 3: Analyze the frames

Read every extracted frame as an image. Do not skip frames — subtle transitions matter.

For each frame, note:
- **What's visible**: shapes, text, UI elements, colors
- **What changed** since the previous frame: position, scale, opacity, color, new/removed elements
- **Timing**: calculate the timestamp from the frame number and extraction rate

Group consecutive frames that show the same state or a continuous motion into **phases**.

### Step 4: Write the animation spec

Create a file named `animation-spec.md` with this structure:

```markdown
# [Name] Animation Spec

**Duration:** Xs | **Resolution:** WxH | **FPS:** N

## Background
- Describe the base/background state

## Animation Phases

### Phase N: [Descriptive Name] (start_time - end_time)
- What happens in this phase
- Specific element descriptions: position, size (in pt), color (hex), opacity
- How elements enter/exit: fade, scale, slide, spring, etc.

[Repeat for each phase]

## Key Design Details

### [Element Name]
- Detailed description with measurements, colors, fonts, spacing

### Color Palette
| Token | Value |
|---|---|
| ... | #XXXXXX |

### Typography
- Font family, weight, size, letter-spacing, case

## Animation Curves
- [Phase]: curve type (ease-in, ease-out, spring, linear, etc.)
```

Guidelines for writing the spec:
- **Use absolute units** (pt, px) for sizes, not relative descriptions like "small" or "large"
- **Use hex colors** — sample from the frames when possible
- **Note animation curves** — spring, ease-in, ease-out, linear
- **Include hold/pause durations** — these are easy to miss but critical for feel
- **Describe spatial relationships** — centered, offset by Xpt, top-left corner, etc.
- **Call out what doesn't move** — knowing what's static is as important as knowing what animates

### Step 5: Deliver the output

Tell the user what was produced:
- `frames/` — extracted frame images
- `animation-spec.md` — the full specification

Then ask the user what platform/framework they want to target for implementation (SwiftUI, React/Framer Motion, CSS, Flutter, etc.).
