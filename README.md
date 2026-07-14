# Green Bite — Website

Healthy food delivery in Baku. *Happiness is a Bite Away.*

Single-file static site (`index.html`) served with [serve](https://www.npmjs.com/package/serve).

## Run locally

```
npm install
npm start
```

## Deploy on Railway

1. Push this repo to GitHub.
2. On [railway.com](https://railway.com): **New Project → Deploy from GitHub repo** → select `GreenBite`.
3. Railway auto-detects Node and runs `npm start` (binds to the `PORT` Railway provides).
4. In the service: **Settings → Networking → Generate Domain** to get a public URL.
