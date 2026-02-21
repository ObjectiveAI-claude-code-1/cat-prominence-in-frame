# cat-prominence-in-frame

Scores how prominently a cat registers as the subject of a photograph. Evaluates the cat's scale in the frame, the deliberateness of its positioning, and its visual dominance over surroundings. Scores high when the cat is large, well-placed, and unmistakably the point of the image; low when small, marginal, or lost in the scene.

## Input

The function accepts a single required field:

| Field | Type | Required | Description |
|---|---|---|---|
| `photograph` | image | Yes | A photograph containing at least one cat. The function evaluates how prominently the cat occupies and commands the frame — its scale, the intent behind its positioning, and its visual dominance over the surroundings. |

No metadata, captions, camera settings, or additional context are needed. The function looks only at the image itself and judges whether the cat commands the space it has been given.

## Output

A scalar score between **0** and **1**.

- **Near 1.0** — The cat is large in the frame, positioned at a natural focal point, and visually dominant over its surroundings. It is unmistakably the subject of the photograph. The image feels like it was taken *because* of the cat.
- **Near 0.5** — The cat is present and recognizable but does not fully command the frame. It may be moderate in size, acceptably but not strongly positioned, or sharing visual weight with its environment.
- **Near 0.0** — The cat is small, distant, pushed to an extreme edge, awkwardly cropped, or dwarfed by its surroundings. It feels incidental — as though it wandered into a photograph that was about something else. The viewer must search or zoom in to appreciate the cat.

## What It Evaluates

The function scores three independent dimensions of subject prominence, then combines them into a single score:

### 1. Scale Within the Frame

How much of the photograph's total area does the cat physically occupy? A cat that fills a generous portion of the image announces itself as the subject without ambiguity — the viewer's eye has nowhere else to go. A cat that occupies only a tiny fraction of the frame becomes one element among many, competing with floors, walls, furniture, and open space for attention. A cat photographed from across a large room, appearing as a small shape among furniture, fails on scale regardless of other qualities. The cat must have been given enough visual real estate to assert itself as the dominant presence in the composition.

### 2. Positional Intent

Does the cat's placement within the frame feel deliberate? A photograph has natural points of visual emphasis — the center, compositionally strong intersections — and a cat positioned at one of these points feels *placed* there, as though the photographer composed the image around the animal. A cat pushed to an extreme edge, awkwardly cropped with key parts of its body sliced away, or tucked into a corner feels incidental — like the photographer was aiming at something else. The cat does not need to be mathematically centered, but its placement must communicate that someone pointed a camera at it on purpose.

### 3. Visual Dominance Over Surroundings

Does the cat feel like the gravitational center of the image, or is it overwhelmed by the environment around it? A cat can be reasonably large and well-positioned yet still fail if the surroundings dwarf it — a small cat on an enormous piece of furniture, or a cat standing in a vast open space, can feel subordinate to the scene. When the cat is truly dominant, the background recedes and surrounding objects feel like context, not competition. The viewer's attention lands on the cat first, naturally and without instruction, because the cat is simply the most substantial thing present.

## Use Cases

- **Content curation** — Filter cat photo collections to surface images where the cat is front and center, not incidentally present in the background of a room.
- **Thumbnail selection** — Identify photographs where the cat is large and prominent enough to read clearly at small display sizes, ensuring thumbnails attract attention.
- **Photo session review** — Help photographers sort through hundreds of shots to find the frames where the cat filled the composition with authority versus the frames where it wandered to the periphery.
- **Quality gating** — Establish a minimum prominence threshold for cat photographs submitted to galleries, contests, or social platforms, ensuring every image makes the cat its unambiguous subject.
- **Dataset filtering** — Prepare training or evaluation datasets of cat imagery by filtering out photographs where the cat is too small, too marginal, or too incidental to be useful.

## What It Does Not Evaluate

This function measures prominence — whether the cat is *there* enough. It does not evaluate:

- **Image quality** — sharpness, noise, resolution, or exposure
- **Aesthetic beauty** — lighting, color, mood, or artistic composition
- **Cat attributes** — breed, expression, posture, or behavior
- **Multiple cats** — the function evaluates overall cat prominence, not individual cats in multi-cat scenes
- **Non-cat subjects** — the function assumes a cat is present and does not detect or verify this