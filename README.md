# Clip Review

Leave feedback on any video: pause it, draw a box on the frame, then record a voice note or type a comment.

Open https://saddydaddy.github.io/clip-review/

1. Drop a video on the page (MP4 with H.264 works best).
2. Pause, drag a box, press **Record voice**, then **Done**.
3. **Export for Claude** saves a zip. Drag it into your chat with Claude.

The transcript uses Chrome's speech recognition, which sends your voice to Google. Set **Transcript** to Off to avoid that; the voice note is still recorded. Nothing else leaves your browser. Videos and comments are kept in the browser on this computer, and clearing the site's data deletes them, so export when you finish.

Keys: Space play or pause, arrows one frame, Shift + arrows one second, R record, F full screen, Esc cancel.

## What is in the zip

- `comments.md`: the list to read
- `comments.json`: the same data (`time`, `seconds`, `frame`, `box` as fractions of the frame, `text`, `textIsAutoTranscript`, `audio`, `image`)
- `frames/`: frames with the box drawn on them
- `audio/`: voice notes

The whole app is `index.html`. There is no build step.
