# web3d brand files

The web3d mark: three arcs rising to the right (a comet's trail, or a wing) under a four-point star, on a navy rounded-square tile. It is the logo for Web 3D and the Pegasus browser. Open `preview.html` (or `preview.png`) to see every file at once.

## Files

| File | Use |
|---|---|
| `mark.svg` | Master, full colour, 200x200. Use at 48 px and above. |
| `mark-small.svg` | Same mark adjusted for 32 px and under: rays dropped, star larger, arcs thicker and spaced further apart. |
| `mark-mono-white.svg` | One colour, white, no tile, transparent background. For dark cloth, dark print, engraving. |
| `mark-mono-navy.svg` | One colour, navy, no tile, transparent background. For light paper, stamps, light cloth. |
| `lockup-dark.svg` | Mark plus "web3d", text in #edeef3, transparent background, for dark backgrounds. |
| `lockup-light.svg` | Mark plus "web3d", text in navy, transparent background, for light backgrounds. |
| `mark-16.png`, `mark-32.png` | Raster of `mark-small.svg`. |
| `mark-48.png` ... `mark-1024.png` | Raster of `mark.svg` at 48, 64, 128, 180, 192, 512, 1024 px. Corners outside the tile are transparent. |
| `favicon.ico` | 16, 32 and 48 px (PNG-compressed entries, the same images as the PNGs). |
| `preview.html`, `preview.png` | Contact sheet; regenerate by opening the HTML. |

The lockup text is converted to outlined paths, so no font is needed to display or print them. The mono files keep the three arcs as separate strokes, the star solid, and the four short rays at 45 degrees around the star, solid: they are the star's twinkle at rest. On the web the rays and the star twinkle every 7 seconds; the CSS is in `C:\src\web3d\index.html` (the `rays` and `star` keyframes), and it stops when a visitor prefers reduced motion. Only the small version drops the rays.

Note on app icons: `mark-180.png`, `mark-192.png` and `mark-512.png` have transparent corners. iOS home-screen icons and some Android launchers want a full opaque square and round it themselves; if so, make an opaque copy with the navy (#141c33) filling the whole square.

## Colours

| Part | Hex |
|---|---|
| Tile and navy text | #141c33 |
| Outer arc (red-orange), stroke 13 | #e8562a |
| Middle arc (orange), stroke 12 | #f2922b |
| Inner arc (yellow), stroke 11 | #f7c548 |
| Star and rays (rays at 60% opacity) | #cfe4ff |
| Lockup text on dark | #edeef3 (the home page's text colour) |
| Preview background | #0a0f1f |

In `mark-small.svg` all three arcs have stroke 15.

## Font

The word "web3d" is set in Marcellus Regular (Astigmatic), at the home page's proportions: letter-spacing 0.06 em, mark 40 px, gap 12 px, text 18.4 px (so the gap is 0.3 of the mark's width). Marcellus is licensed under the SIL Open Font License 1.1 (OFL). Source: https://github.com/google/fonts/tree/main/ofl/marcellus. The font is not shipped in this folder because the lockups use outlined paths; a copy of the font and its OFL.txt were used to produce them. Marcellus has no kerning for the pairs in "web3d".

## Clear space and minimum size

- Clear space: keep at least one-quarter of the tile's width empty on every side of the mark (for a 200-unit mark, 50 units; at 64 px, 16 px). The same margin applies around a lockup.
- Minimum size, full mark (`mark.svg`): 48 px (about 12 mm in print).
- Minimum size, small mark (`mark-small.svg`): 16 px on screen. Below that, do not use the mark.
- Mono print versions: 12 mm wide minimum; the gaps between arcs close up below that.
- Lockups: not below 24 px high.
