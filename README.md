# ASL Master

Learn American Sign Language fingerspelling with your webcam. ASL Master watches your hand in real time and tells you when your hand shape matches the letter, so practice feels like a lesson rather than a flashcard.

**Try it:** https://asl-master-five.vercel.app (laptop or desktop with a webcam; Chrome recommended)

Selected for the **AIED 2026 Interactive Events**.

![ASL Master on a laptop: the camera practice area, the reference hand shape for the letter A, and the letter group A to F](docs/screenshots/practice.png)

## How to use it

1. Open the link and allow camera access. Nothing is recorded or uploaded; hand tracking runs in your browser.
2. Follow the short onboarding to position your hand in the frame (or skip it).
3. Hold the hand shape shown on the right. When it is recognized, the letter is checked off and you move on.
4. Open **Menu** to choose a level:
   - **Level 1 · Learn:** individual letters in small groups (A–F, G–L, …), with a reference image.
   - **Level 2 · Practice:** shuffled letters with no reference image, to build recall.
   - **Level 3 · Learn words:** spell complete words.
   - **Level 4 · Practice words:** spell words on your own.

## What's inside

- Real-time hand tracking with **MediaPipe Hand Landmarker**, with custom rules in `src/asl_logic.ts` that turn 21 hand landmarks into letter decisions
- A learning flow that moves from guided practice to independent recall
- Tuned gesture tolerance and hold time so learners get feedback without false positives
- React, TypeScript, Vite, Tailwind, p5.js

## Run it locally

Requires Node.js 20+. No API key is needed.

```sh
npm install
npm run dev
```

Open http://localhost:3000 and allow camera access.

## Author

Designed and built by [Gaode Gao](https://github.com/gaodegao35) with one teammate, as a Carnegie Mellon University course project. Selected for AIED 2026 Interactive Events. [Demo video](https://youtu.be/VqzE5uIV014).
