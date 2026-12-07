# Patriarch Music

Website for Patriarch Music, a gospel record label. Each artist has their own page with a bio, tracklist, audio player and download links.

## Files

- `index.html` is the whole site: styles, markup and script in one file.
- `Patriarch_Music_Logo.png` is the logo, trimmed to its artwork.

## Run locally

Open `index.html` in a browser. No build step.

## Adding an artist

1. Copy one artist `<main class="view">` block and give it a new `id`.
2. Add the id to the `views` list in the script.
3. Add a menu button and an artist card with a matching `data-go`.
4. Point each track's `<audio>` at a real file and the Download button at the same file.

## Status

Artist photos, bios and audio are placeholders.
