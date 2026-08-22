# Bible AI Scholar

Bible AI Scholar is a full-stack Bible reader and theological study website. It combines offline Scripture reading, multiple translations, bookmarks, personal Bible notes, study games, reading progress, daily devotionals, and an optional AI Scholar connection through OpenRouter or Hugging Face.

## What is included

- Complete Old and New Testament browsing with chapter navigation.
- Local offline translations for CSB and Ilokano 1973, plus supported online translations.
- Click any **verse number** to copy the full reference, translation label, and verse text to the clipboard.
- Click the verse row to bookmark or unbookmark it; English verses also include text-to-speech controls.
- Authentication with hashed passwords and JWT sessions.
- Personal notes, AI note guidance, study progress, game scores, and leaderboard support.
- Six coordinated visual themes: Forest, Light, Dark, Summer Bloom, Lavender, and Ocean.
- Offline-first caching for Scripture and queued study activity synchronization.
- Production `Dockerfile`, `.dockerignore`, `.env.example`, and Railway-compatible start behavior.

## Run locally

The project requires Node.js 18 or newer and PostgreSQL for authentication, notes, progress, and leaderboard features.

```bash
npm install
cp .env.example .env
npm start
```

Open `http://localhost:3000` in a browser. Set `DATABASE_URL` and `JWT_SECRET` in `.env` before registering an account. Scripture browsing uses the bundled JSON files where available and public Bible endpoints for the other translations.

## Publish the full website on Railway

This is the recommended deployment path because the project already includes an Express server and PostgreSQL schema.

1. Create a new Railway project and add a PostgreSQL database.
2. Create a service from this project folder or from its GitHub repository.
3. Set the following service variables:

   ```text
   DATABASE_URL=<Railway PostgreSQL connection string>
   JWT_SECRET=<long random secret>
   NODE_ENV=production
   ```

4. Deploy. Railway uses the included `Dockerfile` automatically when Docker deployment is selected, or it can use the included `npm start` script.
5. Open the generated public domain and register an account to verify authentication, notes, progress, and game persistence.

The server listens on the platform-provided `PORT` value and initializes the tables in `server/schema.sql` on startup. Do not commit a real `.env` file or API keys to source control.

## Publish on another Node host

Use the included Dockerfile with any host that supports Docker and PostgreSQL. The container exposes port `3000`, but the Express server respects the host-provided `PORT` variable. Configure `DATABASE_URL`, `JWT_SECRET`, and `NODE_ENV=production` in the host dashboard.

For a non-Docker Node deployment, use:

```bash
npm ci --omit=dev
npm start
```

## License

This project is released under the MIT License. See `LICENSE` for the full text. Environment files containing secrets are excluded from Git by `.gitignore`.

## Project structure

```text
├── Dockerfile
├── .dockerignore
├── .env.example
├── package.json
├── public/
│   ├── index.html
│   ├── manifest.json
│   ├── sw.js
│   ├── csb.json
│   └── ilokano1973.json
└── server/
    ├── index.js
    └── schema.sql
```
