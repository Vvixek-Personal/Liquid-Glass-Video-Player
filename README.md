<!-- GLOW-LABS-README-HERO:START -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&section=header&color=0%3A0F172A%2C100%3A38BDF8&text=Liquid%20Glass%20Player&fontSize=54&fontColor=FFFFFF&fontAlignY=36&desc=A%20liquid-glass%20video%20experience%20in%20progress&descAlignY=60&animation=fadeIn" alt="Liquid Glass Player banner" />
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player"><img src="https://img.shields.io/github/stars/Vvixek-Personal/Liquid-Glass-Video-Player?style=for-the-badge&logo=github&label=stars" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/github/commit-activity/t/Vvixek-Personal/Liquid-Glass-Video-Player?style=for-the-badge&logo=git&label=commit%20activity" alt="Commit activity" />
  <img src="https://img.shields.io/github/forks/Vvixek-Personal/Liquid-Glass-Video-Player?style=for-the-badge&logo=github&label=forks" alt="Forks" />
  <img src="https://img.shields.io/github/issues/Vvixek-Personal/Liquid-Glass-Video-Player?style=for-the-badge&logo=github&label=issues" alt="Open issues" />
  <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/Liquid-Glass-Video-Player/main?style=for-the-badge&logo=github&label=last%20commit" alt="Last commit" />
  <img src="https://img.shields.io/github/contributors/Vvixek-Personal/Liquid-Glass-Video-Player?style=for-the-badge&logo=github&label=contributors" alt="Contributors" />
  <img src="https://img.shields.io/github/repo-size/Vvixek-Personal/Liquid-Glass-Video-Player?style=for-the-badge&label=repository%20size" alt="Repository size" />
  <img src="https://img.shields.io/github/languages/top/Vvixek-Personal/Liquid-Glass-Video-Player?style=for-the-badge&label=primary%20language" alt="Primary language" />
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player"><img src="https://img.shields.io/badge/EXPLORE-REPOSITORY-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Explore repository" /></a>
  <a href="https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player/issues"><img src="https://img.shields.io/badge/REPORT-AN_ISSUE-E5322D?style=for-the-badge" alt="Report an issue" /></a>
  <a href="https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player/releases"><img src="https://img.shields.io/badge/VIEW-RELEASES-238636?style=for-the-badge&logo=github&logoColor=white" alt="View releases" /></a>
</p>
<p align="center"><strong>Vivek Singh · Glow Labs</strong> &nbsp; <img src="https://img.shields.io/badge/DOCS-26%20DEC%202026-64748B?style=flat-square" alt="Documentation refreshed 26 December 2026" /></p>
<!-- GLOW-LABS-README-HERO:END -->

<div align="center">

# Liquid Glass Video Player

### A liquid-glass visual direction for a future web video player.

An early-stage React and Vite project scaffold exploring the foundations for a browser-based video-player experience.

<br/>

<img src="https://img.shields.io/badge/REACT-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React" />
<img src="https://img.shields.io/badge/TYPESCRIPT-WEB-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/VITE-7-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/STAGE-SCAFFOLD-F59E0B?style=for-the-badge" alt="Early-stage scaffold" />

<br/><br/>

<a href="https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player"><img src="https://img.shields.io/badge/VIEW-REPOSITORY-161B22?style=for-the-badge&logo=github&logoColor=white" alt="View repository" /></a>
<a href="https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player/issues"><img src="https://img.shields.io/badge/REPORT-AN_ISSUE-E5322D?style=for-the-badge" alt="Report an issue" /></a>

<br/><br/>

**Created by Vivek Singh · Glow Labs**

</div>

---

## Project status

This repository is currently a **starter scaffold**, not a completed or usable video player.

The tracked files include the Vite configuration, TypeScript configuration, package manifest and HTML shell. The HTML shell points to <code>/src/main.tsx</code>, but a tracked <code>src/</code> application entry and player implementation are not present in the current repository snapshot.

That means the project does not yet include working video playback, a media library, playback controls, playlists, subtitles or player settings. Those should not be assumed to exist until their implementation is added.

## Intended direction

The repository name describes the visual direction: a web video player concept using a liquid-glass-inspired interface. The specific design system, controls and playback architecture are still to be implemented.

## Current stack

- React 19
- TypeScript
- Vite 7
- Tailwind CSS 4
- Single-file Vite build plugin

## Start developing

Requirements: Node.js and npm compatible with the versions in package.json.

~~~bash
git clone https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player.git
cd Liquid-Glass-Video-Player
npm install
~~~

The Vite scripts are:

| Command | Purpose |
| --- | --- |
| <code>npm run dev</code> | Start the Vite development server |
| <code>npm run build</code> | Build the web app |
| <code>npm run preview</code> | Preview a production build |

The application entry point needs to be added before the scaffold can render a player interface. A build may fail until the missing source entry is created.

## Planned implementation checklist

- [ ] Add the React application entry and root component.
- [ ] Establish the liquid-glass design tokens and responsive layout.
- [ ] Implement file selection and video playback.
- [ ] Add play/pause, seeking, volume and fullscreen controls.
- [ ] Add subtitle and playback-speed support.
- [ ] Add media and error-state handling.
- [ ] Add automated tests for player behavior.

This checklist is a development outline, not a statement that these features are already available.

## License

No LICENSE file is currently present. All rights remain with the respective copyright holder unless a license is added.

## Maintainer & project links

> **Documentation refreshed:** 26 December 2026. This README was checked against the current `main` branch; use the linked Releases page to confirm which packaged builds are published.

Maintained by **Vivek Singh** · **Glow Labs**.

- **Repository:** [Liquid-Glass-Video-Player](https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player)
- **Issues and feedback:** [Open an issue](https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player/issues)
- **Releases:** [View all releases](https://github.com/Vvixek-Personal/Liquid-Glass-Video-Player/releases)
- **GitHub profile:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)

© 2026 Vivek Singh · Glow Labs.

## Connect with me

- **GitHub:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)
- **Studio:** Glow Labs

---

## Additional project notes


## Playback and interface considerations

A video player needs to remain usable while its controls are visible and unobtrusive while content is playing. When refining the interface, consider control discoverability, playback state feedback, timeline accuracy, keyboard access and touch target sizes alongside visual effects.

### Playback verification

Test play and pause, seeking, volume, mute, fullscreen, replay and media loading states where implemented. Include short and long videos, different aspect ratios, portrait clips, missing media and unsupported formats. Check that controls recover correctly after pointer movement, touch interaction and fullscreen transitions.

### Visual and performance quality

Liquid-glass effects should not reduce text contrast or obscure the video. Respect reduced-motion preferences where practical, keep animations lightweight, and verify that overlays adapt to light and dark content. Document browser and codec limitations rather than promising universal playback support.
