# Strategy — Draw the Cutest Puppy

## Goal
Win a pairwise image-judge contest on four criteria: cute at first glance,
craft, originality, fit. One image, 1024x1024 PNG, at most 1 MiB.

## Approach
A front-facing sitting golden cartoon puppy, centred, readable as a puppy in
under a second: big round dark eyes with white highlights, chocolate floppy
ears, dark nose with shine, pink tongue out, red collar with a gold tag,
front paws with toe lines, wagging tail, a rug with paw prints on a warm
cream background.

## Technique
Pure TypeScript, zero dependencies. Every shape is a filled ellipse, polygon
or bezier dot rasterised into a pixel buffer with 2x2 supersampling, then
encoded as PNG with node:zlib (embedded CRC32 + chunk writer). No image is
copied in, no network, deterministic output.

## Why it should win
- First glance: the eyes, ears and tongue land before any detail is read.
- Craft: warm limited palette, symmetric composition, soft shadows.
- Originality: hand-drawn with code, not a photo or a traced illustration.
- Fit: square, high-contrast, cute at thumbnail size as well as full size.
