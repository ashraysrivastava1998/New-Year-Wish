# New Year wish

Plain HTML, CSS and JavaScript. No build step, no packages, no server, no API keys, no AI.

    wish/    the page your people open        -> deploy this folder
    admin/   your private page to make links  -> do NOT deploy, keep it on your computer

## Try it

Open `admin/index.html` in your browser (or use the Live Server extension in VS Code).
Add a name, press **Create link**, then **Open**.

## Deploy

1. Upload only the `wish` folder to a static host such as Netlify, Vercel, Cloudflare Pages or GitHub Pages.
2. Copy the https address the host gives you.
3. Put it in `admin/config.js` as `WISH_URL`.
4. Reload `admin/index.html`. Every link in your list now uses the new address.
5. Test one link on your phone before you send it.

## Change things

- **Ready messages:** edit `messages.js`, and keep the copies in `wish` and `admin` the same.
  Links refer to messages by position, so add new ones at the end of a list and never reorder.
- **Song:** `SONG`, `CH` and `BARS` in `wish/index.html`.
- **Firework sounds:** the `S` object in `wish/index.html`.

## Good to know

- The name and any custom message are stored inside the link (encoded, not encrypted). Anyone with the link can read them.
- Your list of people is saved in your browser only. Clearing browser data removes it.
- Browsers block sound until the first tap, so the song may start then.
- The only outside request is to Google Fonts. Without internet, a system font is used.
