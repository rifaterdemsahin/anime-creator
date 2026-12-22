# anime-creator
Create anime with Higgsfield / Kling 4.5.

## How AI Anime Animation Is Made

A single-page step-by-step guide (`index.html`) built from the extracted skill folders:

- `reverse-anime-style/SKILL.md` — reverse-engineer an anime drawing style into a 10-part recipe and place your photo into it.
- `kling-anime-film/SKILL.md` — plan Characters, Story, Storyboard, and a timed 45-second video prompt for Kling 4.5.

### Links

- **Live site:** https://video-skills-explained.fly.dev/
- **Sections:** [Big Picture](https://video-skills-explained.fly.dev/#pipeline) · [Step 1: Style](https://video-skills-explained.fly.dev/#phase1) · [Step 2: Plan Film](https://video-skills-explained.fly.dev/#phase2) · [Step 3: Prompt](https://video-skills-explained.fly.dev/#prompt) · [Step 4: Render](https://video-skills-explained.fly.dev/#iterate)
- **Fly.io dashboard:** https://fly.io/apps/video-skills-explained

### Deploy

```sh
fly deploy --ha=false
```

Served by `nginx:alpine` (see `Dockerfile` and `fly.toml`). The machine stops when idle and starts again on the next request.
