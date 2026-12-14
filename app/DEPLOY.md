# Putting The Launch Room online with Cloudflare Pages

One-time setup, about 5 minutes. After this, every update pushed to GitHub goes live on its own.

1. Log in at dash.cloudflare.com (a free account is fine).
2. Go to **Workers & Pages** > **Create** > **Pages** > **Connect to Git**.
3. Connect GitHub and choose the repo **missariadne.github.io**.
4. Fill in the build settings:
   - Production branch: `main` (or the working branch while you test)
   - Framework preset: **None**
   - Build command: leave blank
   - Build output directory: `app`
5. Click **Save and Deploy**. You get a free address like `author-dashboard.pages.dev`.
6. Optional: under **Custom domains**, add something like `app.plotpointstudios.com`.

## One link per edition (for separate Etsy listings)

Every buyer gets every edition. The link just picks which one opens first:

| Edition | Listing angle | Link ending |
|---|---|---|
| Plot Point Core (Signature) | ARC tracker for authors | `/` (default) |
| Quiet Linen | Minimalist / any genre | `/?skin=linen` |
| Eclipse | Dark romance | `/?skin=eclipse` |
| Wax & Wick | Dark academia | `/?skin=wax` |
| Starlight Quill | Romantasy | `/?skin=starlight` |
| Bone & Ink | Editorial, quiet luxury | `/?skin=bone` |
| Letterpress | Historical, mystery, literary | `/?skin=press` |
| Field Journal | Cozy, cottagecore, YA | `/?skin=journal` |
| Velvet Hour | Dark romance, romantasy | `/?skin=velvet` |
| Frost | Contemporary, sci-fi, women's fiction | `/?skin=frost` |

The link only sets the look on a buyer's first visit. After that, their own choice in Settings wins.

## Giving it to buyers

- **Hosted link:** the Pages address (or your custom domain).
- **Customer guide:** `app/launch-room-quick-start.pdf` (2 pages). Add it to your Etsy download. It's also built into the app under Quick start guide, where buyers can save their own copy with their room name on it.
- **Download copy:** `app/index.html` is the whole app in one file. Buyers can double-click it and it works in any browser, even offline (fonts fall back to a built-in serif when offline).

## How buyers' data works

- Everything saves in the buyer's own browser. Nothing goes to a server, so there's nothing for you to host, secure, or pay for.
- Settings > Download backup saves a file they can restore on another computer.

## Make it yours (buyer customizing)

Buyers open **Make it yours** in the sidebar. They can:

- start from any edition, one of 8 genre palettes, or **Match my cover**
- fine-tune 5 colors; a readability check flags hard-to-read pairs and fixes them in one click
- choose from 8 heading fonts and 6 body fonts, plus a decoration (or upload their own)
- add a room name and logo, which show in the sidebar and on quote graphics
- save several looks and share them as a short look code

Custom looks are saved in the buyer's browser and included in their backup file.
