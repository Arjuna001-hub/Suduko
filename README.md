# Sudoku — Neon Edition

A static HTML/CSS/JavaScript Sudoku game. No framework, build step, database, or server required.

## Deploy to Cloudflare Pages

### Direct Upload
1. Open https://dash.cloudflare.com/
2. Go to **Workers & Pages** → **Create** → **Pages** → **Upload assets** (wording may vary).
3. Create a project, for example `sudoku-neon`.
4. Upload the `index.html` file (or upload the extracted folder).
5. Deploy. Cloudflare will provide a `*.pages.dev` address.

### GitHub deployment
1. Create a GitHub repository and upload `index.html` to the repository root.
2. In Cloudflare Dashboard, open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select the repository.
4. Set **Framework preset** to `None`.
5. Set **Build command** to blank / no build command.
6. Set **Build output directory** to `/` (repository root, if accepted by the dashboard).
7. Save and deploy.

## Custom domain
Open the Pages project → **Custom domains** → **Set up a domain**, then follow Cloudflare's DNS instructions. You can use a subdomain such as `sudoku.example.com`.

## Local preview
Open `index.html` directly in a browser, or run:
`python -m http.server 8000`
Then visit `http://localhost:8000`.
