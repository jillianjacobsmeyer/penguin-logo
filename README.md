# Penguin Logo

Simple unique 2D penguin logo generated with Grok.

![Penguin Logo](penguin-logo.jpg)


from PIL import Image, ImageFilter
import numpy as np

# Load your pixelated smiley face
image = Image.open("smiley.png").convert("RGB")

# Upscale the image
scale = 8
final_size = (image.width * scale, image.height * scale)

# Create animation frames
frames = []
steps = 30

for i in range(steps + 1):
    progress = i / steps

    # Gradually increase resolution
    small_width = max(2, int(image.width * (0.15 + 0.85 * progress)))
    small_height = max(2, int(image.height * (0.15 + 0.85 * progress)))

    # Resize progressively
    small = image.resize(
        (small_width, small_height),
        Image.Resampling.BILINEAR
    )

    smooth = small.resize(
        final_size,
        Image.Resampling.LANCZOS
    )

    # Gradually sharpen the image
    sharpness = smooth.filter(
        ImageFilter.UnsharpMask(
            radius=2,
            percent=150,
            threshold=3
        )
    )

    frame = Image.blend(
        smooth,
        sharpness,
        progress
    )

    frames.append(frame)

# Save as animated GIF
frames[0].save(
    "clear_smiley.gif",
    save_all=True,
    append_images=frames[1:],
    duration=80,
    loop=0
)

print("GIF created: clear_smiley.gif")
