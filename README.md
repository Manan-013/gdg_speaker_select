# Cloud Community Days 2026 · Udaipur — Speaker Select

A game-style "character select" screen for the Cloud Community Days 2026 (GDG Cloud Udaipur) speakers.

## Run it

It's a single static page. Serve the folder with any static server and open it in a browser, for example:

```
python -m http.server 5173
```

then go to http://localhost:5173. (Opening `index.html` directly from disk may block the video and fonts.)

## Controls

| Action | Keyboard | Gamepad | Mouse / touch |
|---|---|---|---|
| Start (after loading) | any key | A | click / tap |
| Browse speakers | ← → or A / D | D-pad / left stick | arrows, click a card, swipe |
| Select / Continue | Enter or Space | A | SELECT / CONTINUE button |
| Back | Esc or Backspace | B | Back in the controls bar |
| Music on/off | M | | Music in the controls bar |

## Editing

- **Speakers:** the `SPEAKERS` list near the top of the script in `index.html` (name, role, tag, location, talk, about, picture).
- **Pictures:** `assets/<id>.jpg`.
- **Background:** `assets/bg.mp4` (with `assets/bg.jpg` as the fallback image).
- **Music:** `assets/music.mp3`; volume is `MUSIC_VOLUME` in `index.html`.
- **Sound effects:** generated in the browser; overall level is `SFX_VOLUME` in `index.html`.
