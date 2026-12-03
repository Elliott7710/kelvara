# Kelvara

An open-source gallery of animated React components built on real physics. Each component has a live preview, its full source, and a prompt that recreates it in an AI coding tool.

Built with Vite, React and TypeScript. It is a static site, so it can be hosted for free.

## Run it on your computer

```bash
npm install
npm run dev
```

Open the address it prints (usually http://localhost:5173).

## Add a component

1. Put a self-contained component in `src/library/`, for example `src/library/MyThing.tsx`.
2. In `src/registry.ts`, import the component and its source (`import mySrc from "./library/MyThing.tsx?raw"`), then add an entry to the `items` list with a title, category, description, physics note, tags and prompt.

It appears in the gallery, the category filter and search automatically. The Code tab shows the real source file, so the code and the demo can't drift apart.

Keep each component to one file with no extra packages, and respect `prefers-reduced-motion`.

## Put your name and links in

Edit `src/config.ts` to set your GitHub link. Edit the LinkedIn link in `src/components/Footer.tsx`.

## Deploy on Cloudflare (free)

1. Push this folder to a GitHub repository.
2. In the Cloudflare dashboard, go to **Workers & Pages**, create a new project and choose **Pages**, then **Import an existing Git repository**.
3. Pick your repository and use these settings:
   - Framework preset: **Vite** (or None)
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Environment variable (only if the build fails on an old Node version): `NODE_VERSION` = `22`
4. Save and deploy. Every push to the main branch redeploys the site.
5. To use your own domain, open the project's **Custom domains** tab and add it. If the domain is bought through Cloudflare, this takes a couple of clicks.

Cloudflare serves `index.html` for unknown paths, so links like `/components/tilt-card` work when opened directly.

Check Cloudflare's current free-plan limits before launch. A static site this size is very small.

## License

MIT. See `LICENSE`.
