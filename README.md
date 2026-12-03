# Kisan Catalog Assistant — clickable prototype

A voice-first Hindi prototype of an assistant that helps a low-literacy farmer or small seller catalogue products on DigiCatalog. Where the seller has no packaging, the assistant also produces a compliant label.

The site is static HTML with no build step.

| Path | What it is |
| --- | --- |
| `/` (`public/index.html`) | The app: full screen on a phone or tablet. On a laptop or desktop it sits in a phone frame beside a one-line summary, a QR code to open it on a phone, and a "Watch Sunita's story" button that plays the first flow by itself (about four minutes, English captions, recorded Hindi voice, with Pause, Back and Next). The first flow ends on a "What just happened" screen. Works offline once loaded, fonts embedded. Share this link with reviewers. |
| `/walkthrough` (`public/walkthrough.html`) | The desktop walkthrough. A phone frame sits beside developer notes. For each step the notes list the DigiCatalog API used, whether the step is Reuse, Extend or New, and the requirement IDs. |

## Flows

1. **F1 Sunita (turmeric powder), first-time seller.** Sign-in, cataloguing, brand creation, review, packaging, label and printing.
2. **F2 Ramesh (fruit cart), daily vendor.** One photo of the cart, the day's stock and prices by voice, and midday and evening updates.
3. **F3, a returning seller adding a second product.**
4. **F4, fixing a product after the reviewer sends it back.**

The microphone is simulated. Tapping it fills in the sample answer. Hindi speech uses the browser's Web Speech API, so it plays only where the device has a Hindi voice installed. All names, numbers and prices are sample data.

## Deploy

Import this repository in Vercel. Use framework preset "Other", no build command, and output directory `public`; `vercel.json` already sets these. Every push to `main` redeploys. Pages send `X-Robots-Tag: noindex`.

Icons come from [Lucide](https://lucide.dev) (ISC licence).
