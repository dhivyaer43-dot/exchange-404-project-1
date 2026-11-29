# Exchange 404: The Night Line

**World:** Haunted
**Lost place:** A telephone exchange that closed years ago. One line still answers.

**Live site:** https://exquisite-fairy-31667c.netlify.app/
**Try the 404:** https://exquisite-fairy-31667c.netlify.app/ghost
**Nested 404:** https://exquisite-fairy-31667c.netlify.app/deep/lost/page

## The idea
Any missing URL lands on the old exchange. The page shows which address was dialed, explains in plain words that it does not exist, and keeps a "Go to the home page" link visible at all times.

A note on the wall hints at the secret: subscriber 404 still answers. Dial **4-0-4** on the rotary dial to hear the Night Operator's final log, which ends with a link home. Dialing 000 unlocks an extra hint.

## Stack
Plain HTML, CSS and JavaScript. No frameworks, no build step, no external fonts, images or audio. The page is silent.

## Files
- `index.html`: home page
- `404.html`: the 404 experience (all CSS and JS inline)

## Run locally
Open `index.html` in a browser. To see the 404 page, open `404.html` directly.

## How the real HTTP 404 works
The site is hosted on Netlify. Netlify automatically serves `404.html` with HTTP status 404 for every path that does not exist, shallow or nested. There is no redirect and no catch-all route.

Check it yourself:

    curl -I https://exquisite-fairy-31667c.netlify.app/ghost
    curl -I https://exquisite-fairy-31667c.netlify.app/a/b/c

Both return `HTTP/2 404`.

## Accessibility
- The dial is made of real buttons: works with keyboard (Tab and Enter), mouse and touch
- Visible focus outlines
- Status messages use `aria-live`
- `prefers-reduced-motion` is respected
- Works at 360px width
- No sound

## AI disclosure
Claude (Anthropic) helped with the concept, design and code. No other AI tools were used.

## Asset credits
No external assets. System fonts only (Georgia, Courier New).
