# Salem Block 45 Housing Proposal

Live presentation: https://salemhousingfoundation2.pages.dev/

Eight-page mobile-responsive pitch with site and concept imagery, plus a detailed appendix and model CSV files. Financial values and tax treatment are illustrative assumptions; see the presentation notes.

## Hosting

Cloudflare Pages project: `salemhousingfoundation2` (production branch `main`). This existing project uses direct uploads, not automatic GitHub deployment. The files in this repository match the published package.

To publish later updates using an authenticated Wrangler installation:

```
npx wrangler pages deploy . --project-name salemhousingfoundation2 --branch main
```

Open `index.html` for the main pitch. Keep the `assets` folder beside it.
