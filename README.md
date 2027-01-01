<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=190&section=header&color=0%3A0F172A%2C100%3A38BDF8&text=Liquid%20Glass%20Video%20Player&fontSize=52&fontColor=FFFFFF&fontAlignY=38&desc=A%20glass-inspired%20direction%20for%20a%20browser%20video%20experience.&descAlignY=60&animation=fadeIn" alt="Liquid Glass Video Player banner">
</p>
<p align="center"><a href="https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player"><img src="https://img.shields.io/github/stars/Vvixek-Personal/Liquid-Glass-Video-Player?style=flat-square&logo=github&label=stars" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/commit-activity/m/Vvixek-Personal/Liquid-Glass-Video-Player?style=flat-square&logo=git&label=commit%20activity" alt="Monthly commit activity">
  <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/Liquid-Glass-Video-Player?style=flat-square&logo=github&label=last%20updated" alt="Last commit">
  <a href="https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player">Repository</a> · <a href="https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player/issues">Issues and feedback</a>
</p>

<div align="center">

# Liquid Glass Video Player

### A glass-inspired direction for a browser video experience.

**Vivek Singh · Glow Labs**

</div>

---

## Overview

Liquid Glass Video Player is an early-stage React and Vite project exploring the visual foundation for a browser-based video player.

**This repository is currently a scaffold, not a working video player.** The tracked files include the package manifest, Vite configuration, TypeScript configuration and HTML shell. The HTML shell references <code>/src/main.tsx</code>, but the current repository snapshot does not include the application source entry or playback implementation.

## Current status

The following are intended areas of development, not completed features:

- [ ] Add the React application entry and root component.
- [ ] Establish the liquid-glass design tokens and responsive layout.
- [ ] Add local file selection and HTML video playback.
- [ ] Implement play/pause, seeking, volume and fullscreen controls.
- [ ] Add subtitle and playback-speed support.
- [ ] Add media error handling and accessible controls.
- [ ] Add tests for player behavior.

There is no media library, playlist manager, subtitle system or functioning playback interface in the current tracked source.

## Technology

- React 19
- TypeScript 5
- Vite 7
- Tailwind CSS 4
- Vite single-file build plugin

## Run locally

### Requirements

- Node.js compatible with the installed Vite version.
- npm.

~~~bash
git clone https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player.git
cd Liquid-Glass-Video-Player
npm install
npm run dev
~~~

### Available scripts

| Command | Purpose |
|---|---|
| <code>npm run dev</code> | Start the Vite development server |
| <code>npm run build</code> | Build the web app |
| <code>npm run preview</code> | Preview a production build |

The development entry point needs to be added before the scaffold can render a player. A production build may fail until the missing source entry is created.

## Contributing

The most useful first contribution is to add the application entry and a minimal responsive player shell, then build playback behavior in small, testable steps. Keep the visual system separate from media state and test keyboard, pointer and touch interactions.

---

## Connect with me

- **Developer:** Vivek Singh
- **Studio:** Glow Labs
- **GitHub:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)
- **Project:** [Liquid-Glass-Video-Player](https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player)

_No LICENSE file is currently included in this repository._

