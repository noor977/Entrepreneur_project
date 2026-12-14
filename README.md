# Founder-Led Media

Website for Founder-Led Media, the agency that turns founders into media brands. Production is by MuqeetVisuals.

The site is a single static page (`index.html`) with no build step, and it deploys on Vercel as-is.

## Deploy on Vercel

1. Push this repository to GitHub.
2. On vercel.com, go to **Add New**, then **Project**, and import this repository.
3. Set **Framework Preset** to **Other**. Leave the build command and output directory empty.
4. Click **Deploy**.

## Adding reel videos

1. Put MP4 files in the `reel/` folder. Keep each under about 30 MB, ideally 15–60 seconds long.
2. In `index.html`, find `const VIDEOS=[` and set `src` for each card, for example `src:'reel/clip-1.mp4'`.
3. Commit and push. Vercel redeploys automatically.

On a computer, each video plays silently when the mouse hovers over it. On a phone, it plays when scrolled into view. Tapping a clip turns the sound on.

## Contact

The WhatsApp numbers are 0317 7197455 (Abdul Muqeet) and 0300 8419414 (Rana Basil Khan).
