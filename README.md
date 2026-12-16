# Megha Singh — Software Test Engineer Portfolio

This is a static website. The main page is `index.html`.

## Deploy on Render
1. Push the contents of this folder to a GitHub repository.
2. In Render, choose **New → Static Site** and connect that repository.
3. Set **Build Command** to blank (or `echo "Static site"` if the UI requires a command).
4. Set **Publish Directory** to `.`.
5. Click **Create Static Site**.

## Deploy on Cloudflare Pages
1. Push this folder to a GitHub repository.
2. In Cloudflare Dashboard, open **Workers & Pages → Create → Pages → Connect to Git**.
3. Select the repository.
4. Choose no framework / static HTML. Leave build command blank and set build output directory to `/`.
5. Deploy.

Cloudflare Tunnel is not the same as static hosting. It exposes a server running on your own computer; use Cloudflare Pages for a free, persistent public portfolio URL.
