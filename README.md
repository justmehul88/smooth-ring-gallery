# Smooth Ring Gallery

A free, open-source [Framer](https://www.framer.com) code component: a 3D ring gallery where cards orbit in a smooth carousel. Drag, scroll or click to rotate, with optional glass-edge cards, parallax tilt, shine, depth blur and more.

By [Mehul (@justmehul)](https://framer.com/@justmehul).

## Use it in Framer

1. In your Framer project, open **Assets > Code** and create a new code file named `SmoothRingGallery`.
2. Replace its contents with [`SmoothRingGallery.tsx`](./SmoothRingGallery.tsx) from this repo.
3. Drag **SmoothRingGallery** from Assets onto your canvas and configure it from the properties panel.

The component has no dependencies beyond `react` and `framer`.

## Features

- Orbiting 3D ring of image cards with drag, mouse wheel, autoplay, snap and click-to-focus
- Per-card title, number and optional link (open in the same or a new tab)
- Optional glass 3D edges, shadow, overlay, vignette and border
- Color grades (luxury, cinematic, warm, mono, neon), textures, and card masks (rounded, circle, arch, ticket)
- Parallax tilt, hover lift, shine sweep, image distortion, depth blur and depth fog
- Quality presets (lite, balanced, ultra) and a responsive scale for small screens

## Property controls

| Group | What it controls |
| --- | --- |
| Media | Cards: image, title, link, open in new tab (up to 30) |
| View | Quality preset |
| Layout | Card size, X/Y offset, scale, perspective, responsive |
| Ring | Radius, depth, tilt, card rotation, active scale, safe spacing, pyramid depth |
| Motion | Autoplay and speed, smoothness, pause on hover, drag, wheel, snap, click focus |
| Look | Background, radius, image fit, glass 3D, shadow, overlay, vignette, border |
| Effects | Grade, parallax tilt, depth blur, depth dim, hover lift, shine, fog, image distort, texture, mask |
| Caption | Title and number visibility and fonts, color, text shadow |

## Notes

- The demo images in the default cards are loaded from Unsplash. Replace them with your own images in the **Media** control.
- Inside the Framer canvas the ring stays still (static render) to keep the editor fast.

## Follow / Connect

- X (Twitter): [@just_minal](https://x.com/just_minal) and [@justmehul](https://x.com/justmehul)
- Store: [justminal.getly.page](https://justminal.getly.page)
- Framer profile: [framer.com/@justmehul](https://framer.com/@justmehul)
- Framer profile: [framer.com/@just-minal](https://www.framer.com/@just-minal/)

## License

[MIT](./LICENSE) © 2026 Mehul Chauhan. Free to use in personal and commercial projects.
