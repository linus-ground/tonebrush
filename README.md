# Tonebrush

Tonebrush is a drawing app for macOS made for drawing itself: sketching, value studies (dessin), timed croquis, and inking and toning in a comic style. It keeps the tools of a drawing desk — pencils, charcoal, ink, paper, a blending stump, screentone — and leaves photo editing to other apps.

<picture>
  <source srcset="docs/images/materials-dark.png" media="(prefers-color-scheme: dark)">
  <img src="docs/images/materials-light.png" width="800" alt="Tonebrush with a sheet of pencil, charcoal, conté, ink and airbrush strokes on ivory drawing paper">
</picture>

This repository is used for distribution only. It contains no source code. Installers (DMG) are published under [Releases](https://github.com/linus-ground/tonebrush/releases), and the website and update feed are served from [GitHub Pages](https://linus-ground.github.io/tonebrush/).

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 26 Tahoe or later
- A pen tablet is recommended (pressure is used by every brush); the mouse also works

Intel-based Macs are not supported.

## Installation

1. Download `Tonebrush-x.y.z.dmg` from the [latest release](https://github.com/linus-ground/tonebrush/releases/latest).
2. Open the disk image and drag Tonebrush into the Applications folder.
3. Launch Tonebrush from the Applications folder.

## Features

- **Materials**: 2H to 6B pencils, charcoal, conté, G pen, fineliner, brush pen, marker, airbrushes, blending stump and finger, eraser and kneaded eraser, and a screentone brush, each with a sample stroke. Adjust any of them or save your own.
- **Paper**: white, ivory, grey, kraft or dark paper, smooth or with drawing-paper, rough or canvas texture. Grainy media catch the paper's tooth at light pressure and fill it in as you press harder. The paper is not a layer: erasing shows it, and exports include it.
- **Drawing aids**: a floating reference image window (zoom, flip, grayscale, keep on top), a grayscale view for checking values, thirds, grid and center guides, symmetry (mirror, four ways, radial) and one- and two-point perspective guides.
- **Figure guides**: light construction lines of a figure or a face to draw over, on their own layer — standing figures from the front, 45°, 90° and behind, eight poses in motion, four camera angles, heads at every angle and a 15-angle head sheet. Drawn as a ball-jointed doll, skeleton lines, masses or both, in realistic, fashion, manga or SD proportions with a head-units scale. Optional 3D shading shows light and cast shadows from seven light directions. You can also turn your own picture into a guide. Saved with the drawing but never exported.
- **Croquis**: pick a folder of photos, a time per pose and a number of poses. Each pose gets a new canvas and the next photo, with a countdown; every drawing is saved, and your current drawing comes back when the session ends.
- **Coloring and screentone**: clipping layers, normal, multiply, screen, overlay, add, darken and lighten blend modes, fills bounded by the line art (reference layers), dot, line and sand tones with gradient tones and presets.
- **Shapes**: lasso selections you can move, scale, rotate and flip (⌘T); cut, copy and paste, including pictures from other apps; canvas size and crop.
- **Documents**: layers and folders, one document per tab (or window), every open drawing saved automatically and restored at the next launch, `.tonebrush` files, PNG, JPEG and PSD export (layers kept), and timelapse recording.
- **Pen input**: every sample from the tablet is used, and pressure shapes size, opacity and grain. A pressure curve is in Settings.
- Korean and English — choose the language in Settings.

## Updates

Tonebrush checks for updates once a day using [Sparkle](https://sparkle-project.org). When a new version is available, Tonebrush shows a prompt; choosing **Install Update** downloads, verifies, and installs it, then relaunches the app. To check manually, choose **Tonebrush > Check for Updates…**, or click **Check for Updates…** next to the version in Settings. Automatic checks can be turned off in Settings.

Your drawings and settings are preserved across updates.

## License

Tonebrush is distributed under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). It may be used and shared freely for noncommercial purposes, such as personal use, study, research, and use by noncommercial organizations. Commercial use is not permitted.

Third-party components and their licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Repository contents

| Path | Description |
|------|-------------|
| `docs/index.html` | Website (GitHub Pages) |
| `docs/appcast.xml` | Update feed read by the app. Each release is signed with an EdDSA key, and the app installs only updates whose signature matches. |
| `LICENSE.md` | License |
| `THIRD-PARTY-NOTICES.md` | Third-party notices |
