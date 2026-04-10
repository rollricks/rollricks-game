# RollRicks 10 Second Challenge

A standalone browser mini-game used as a discount-unlock promo for RollRicks street food cart in Jabalpur. Players stop a hidden timer as close to 10 seconds as possible to win a discount tier.

## Files
- `index.html` — Complete self-contained game (HTML + CSS + JS, no build step)
- `vercel.json` — Static hosting config

## Run locally
Open `index.html` in any browser. No dependencies.

## Deploy
Push to a Vercel project — it's a static site, no build command needed.

## Why it lives in its own repo
This was originally committed on top of the main RollRicks Next.js app and accidentally wiped that codebase on the live deployment. The game has been moved here so the main [rollricks](https://github.com/rollricks/rollricks) repo can host the Next.js storefront without conflict.
