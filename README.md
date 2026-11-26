# Hackathon template

A blank React and Vite app, served as static assets by a Cloudflare Worker at `leoreche.com/placeholder-path-2`, plus a blank slide deck.

## Commands

| Command           | What it does                                |
| ----------------- | ------------------------------------------- |
| `npm install`     | Install dependencies                        |
| `npm run dev`     | Local development with hot reload           |
| `npm run preview` | Build and serve through the Workers runtime |
| `npm run deploy`  | Build and publish to Cloudflare from here   |

Local URL: `http://localhost:8080/placeholder-path-2/`

## Deploying

Cloudflare builds and deploys every push to `main`, using `npm run build` and `npx wrangler deploy`.

## Slides

Open `slides.html` in a browser. Press `H` for shortcuts, `P` for presenter view and `F` for fullscreen.

- Each `<section class="slide">` is one slide.
- Elements with `class="step"` appear one at a time.
- Text inside `<aside class="notes">` shows in presenter view.
- To add an image, create an `assets` folder and replace the `<span>` inside the `sketch` button with `<img src="assets/your-image.png" alt="">`.

## Changing the name or path

| File             | Setting                                 |
| ---------------- | --------------------------------------- |
| `vite.config.js` | `base`                                  |
| `wrangler.jsonc` | `name`, `assets.base_path` and `routes` |
| `package.json`   | `name`                                  |
| `README.md`      | The URLs above                          |
