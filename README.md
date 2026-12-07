# Clap Sebastian’s Cheeks Clicker

A static browser game. No framework, build step, or backend is required.

## Run locally

You can simply open `index.html` in a browser.

Alternatively, with Node.js installed:

```bash
npm run dev
```

## Deploy to GitHub Pages

1. Create a GitHub repository.
2. Upload the contents of this folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

The `index.html` file is at the repository root so GitHub Pages can serve it directly.

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Use the **Other** framework preset.
4. Leave the build command empty and set the output directory to `.` (the project root).
5. Deploy.

You can also deploy the folder using the Vercel CLI:

```bash
npx vercel
```

## Notes

- Game progress, settings, and any uploaded photo are stored in the visitor’s browser using `localStorage`.
- Saves are local to each browser/device; they are not synchronized between devices.
- `app.json` is included as project metadata. GitHub Pages and Vercel do not require it for this static site.
