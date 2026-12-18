# Sangole Family · Bappa Invitation

A mobile-first Ganpati invitation that brings the event details, highlights and directions together in one shareable page. Guests can control the music while reading.

**React 19 · TypeScript · Vite 6 · GSAP · Lucide React**

[View the entry screen](p1-entry.png)

## Guest experience

Intro → Welcome → Event details → Attractions → Location → Closing

[App.tsx](src/App.tsx) coordinates the six sections and the [audio controller](src/components/common/AudioController.tsx). Shared styling lives in [globals.css](src/styles/globals.css).

## Run locally

Use Node.js 22 with npm. From the repository root run

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. To check the production build and preview it locally, run

```sh
npm run build
npm run preview
```

The build runs TypeScript checks before Vite writes the static site to `dist/`.

## Before sharing an invitation

- Check the date, venue and map destination on a phone. Confirm the host is comfortable publishing those details.
- Test the opening interaction, music toggle and scrolling with sound disabled.
- Check the production preview on a narrow screen and a desktop. Verify that images and audio load.
- Use only photos and music you have permission to publish. Keep credentials out of browser code.
