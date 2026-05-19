# PhotoControl Prototype

Hi-fi clickable prototype of PhotoControl.

## Deploy to Vercel

The fastest way:

1. Go to https://vercel.com/new
2. Drag this folder onto the page (or click "Browse" and select it)
3. Click **Deploy** — no settings needed
4. ~10 seconds later you get a `https://photocontrol-xxx.vercel.app` URL to share

### Or via CLI

```bash
npm i -g vercel
cd deploy
vercel --prod
```

That's it — `index.html` is fully self-contained (only CDNs for React/Babel/fonts/photo placeholders).
