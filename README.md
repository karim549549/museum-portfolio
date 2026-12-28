# The Museum

A portfolio you walk through as a 3D gallery. Scroll or swipe to walk, move the cursor to look around, and click a piece to fly up to it.

**[Walk in](https://museum-sigma-five.vercel.app)**

![Walking through the museum](docs/preview.webp)

## What it does

- Hangs every work from one data file, `content/works.json`, and lays the room out to fit.
- Flies to a piece when you click it, and brings you back to where you stood.
- Uses lighting rendered ahead of time in Blender, so the room stays light to run.
- Falls back to a flat grid for reduced motion, or when the device can't draw 3D.

## Built with

Next.js, React, TypeScript, Three.js with React Three Fiber, and Blender.

## Run it

You need Node.js 20 or newer.

```bash
npm ci
npm run dev
```

`npm run verify` runs the type check, lint, tests and build together.

## Where things are

| Path | What it holds |
| --- | --- |
| `content/works.json` | The works on the walls |
| `src/features/gallery/scene/` | The room, paintings, lights and camera |
| `src/features/gallery/logic/` | Layout and motion maths, with tests |
| `src/features/gallery/grid/` | The flat grid |
| `docs/` | Product notes, architecture and every animation |

The step-by-step prompts used to build it with AI agents are in [docs/AGENT_HANDOFF.md](docs/AGENT_HANDOFF.md).
