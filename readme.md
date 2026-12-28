// κλεψύδρα / klepsydra (formerly prothesmia)

![visual](klepsydra.png)

it's a simple pomodoro timer. rather clean relative to ones usually available; heavy on customizations. no framework or backend; plain html/css/js, with custom configs stored in your browser's localStorage.

the timer itself is the usual shape. focus, short break and long break each get their own duration; a long break arrives after `long break after` focus sessions; the next session can start automatically if `auto-start next: true`. switching tabs doesn't stop the timer; it keeps running and the tab somewhat "blinks". starting another mode pauses the running one instead of resetting it. you can rename the caption under the ring.

most of the work went into appearance. there are four presets: mono / noir / paper / dusk; additionally, custom rim colors. three button styles: translucent, opaque, and retro (seven-segment digits + indicator lights). custom background images or youtube videos with `image opacity` and `dark overlay`; only works with translucent buttons. timer elements can be dragged and resized (`reposition timer elements`); there's a small notes widget that supports basic markdown.

audio is toggleable per source. the background video can have its own volume; you can import an audio file to loop; a youtube card plays a video or playlist with a seek bar and prev / next.

to run it locally, any static file server will do:
```
python -m http.server 9999
```
then open localhost:9999. the page is index.html; the timer logic and page code is in app.js; storage / themes / settings panel / audio config in shared.js; styles.css - css obviously.

two things: active timer progress isn't saved across reloads (settings, theme, notes and audio choices are); uploaded images and audio are stored as data URLs, so a very large file can hit the browser's localStorage quota.

PRs welcome.

## license

[MIT](LICENSE)
