# anime-creator
Create anime with higgsfield

## Video skills explainer site

A one-page site (`index.html`) that explains the two video skill folders, `reverse-any-video` and `gym-edit`: what each file does and why it's used.

- **Live site:** https://video-skills-explained.fly.dev/
- **Sections:** [Overview](https://video-skills-explained.fly.dev/#overview) · [reverse-any-video](https://video-skills-explained.fly.dev/#rav) · [gym-edit](https://video-skills-explained.fly.dev/#gym) · [Using them together](https://video-skills-explained.fly.dev/#together) · [Shared patterns](https://video-skills-explained.fly.dev/#shared)
- **Fly.io dashboard:** https://fly.io/apps/video-skills-explained

### Deploy

```sh
fly deploy --ha=false
```

Served by `nginx:alpine` (see `Dockerfile` and `fly.toml`). The machine stops when idle and starts again on the next request.
