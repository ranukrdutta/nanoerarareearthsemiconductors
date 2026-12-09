# NanoERa Medicare: corrected site for GitHub Pages

`index.html` is your original page (same design, same content, same sections), with fixes for blank-screen risks. It is one self-contained file: no build step, no JavaScript libraries, no images, no asset paths.

## Publish on GitHub Pages
1. Put `index.html` and `.nojekyll` in the **root** of the repository (not in a sub-folder). The other files are optional.
2. Repository **Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save**.
3. Wait 1 to 2 minutes, then open `https://ranukrdutta.github.io/nanoerarareearth/`. Hard refresh (Ctrl+Shift+R) if you see the old page.

## What was actually wrong (diagnosis)
1. **No `index.html` in the repository.** Fetching your live URL returned only GitHub's default Jekyll page showing the title "nanoerarareearth" and nothing else. GitHub Pages only serves a file named exactly `index.html`; your file had a long different name. This is the most likely cause of what you saw.
2. **Render-blocking Google Fonts link.** In the original, the fonts stylesheet blocks the first paint. In my test, when that request hung (as on some filtered or slow networks) the original page **never painted a frame**. This is now non-blocking.

I could not reproduce a JavaScript or CSS crash: the original's HTML is valid (balanced tags, no duplicate ids, all `#anchors` exist), its script passes `node --check`, and it rendered correctly under a sub-directory path. So no logic in your design was changed.

## Changes made (nothing removed)
- Renamed to `index.html`; added `.nojekyll` so GitHub does not run Jekyll on it.
- Fonts load without blocking rendering (`media="print"` swap, with a `<noscript>` fallback). The CSS already falls back to system fonts.
- Added an inline favicon (removes a 404 request).
- Added an `@supports` fallback so the gradient word "engineered" can never turn invisible.
- **JavaScript fallback:** the rare-earth tiles, element detail panel, scale bars and wafer dies are now also present as static HTML. JavaScript replaces them with the interactive versions only after building them completely, and each feature is wrapped in try/catch. If JavaScript is off or fails, all content stays visible (just not clickable or animated).
- Scale-bar animation also fires after 4 s even if the scroll observer never does.
- The static fallback is generated from the same data as the script. If you edit an element or measurement later, edit both the array in the script and the matching static markup.

## Tests actually run
Headless Chromium 158 (Playwright), page served by `python3 -m http.server` under the path `/nanoerarareearth/` (same shape as GitHub Pages). Script: `tests/browser_test.py`.

| Test | Result |
|---|---|
| Original under sub-directory, normal network | Renders; 17 tiles, 7 bars, no errors |
| Original, Google Fonts request hanging | **No first paint** (screenshot timed out) |
| Fixed, normal | Renders; 17 clickable tiles, 7 bars, 256 dies, no errors |
| Fixed, Google Fonts hanging | Renders fully |
| Fixed, JavaScript disabled | All content visible: 17 static tiles, 7 bars, Neodymium detail, no clickable buttons |
| Fixed, script forced to throw on its first line | All content visible, same as above |
| Fixed, click Europium tile | Detail changes Neodymium to Europium; one tile pressed |
| Fixed, scale bars after scroll | Animate to widths 100%, 81.3%, 65.5%, 46.8%, 33.7%, 15%, 4.4% |
| Mobile 390 px width, dark mode | Renders; no horizontal overflow |

Not tested: Firefox and Safari; a real deploy to GitHub Pages (I cannot access your repository); the actual Google Fonts files loading (my sandbox has no internet, so system fonts were shown). `tests/original-uploaded.html` is your unmodified file for comparison.
