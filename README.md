# Fruit Seas — GitHub Pages

A static, single-page Three.js game. GitHub Pages can host the game files, but it does not provide a server, secure authentication, or a cloud database.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `fruit-seas`).
2. Upload `index.html` and `.nojekyll` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/(root)`, then save.
6. Wait for GitHub Pages to publish and open the URL shown on the Pages settings screen.

The game uses Three.js from cdnjs, so players need an internet connection to load that library.

## Current save behaviour

- Local profiles and game saves use this browser's `localStorage`.
- Saves do not automatically follow a player to another browser or device.
- Export/Import lets players move a save manually. Keep exported save codes private.
- These local profiles are not secure online accounts. Do not use them to protect purchases or valuable player entitlements.

## Cloud saves later

GitHub Pages is static hosting. For real accounts and cross-device saves, connect a backend such as Supabase Auth + Postgres. Keep database permissions enforced with Row Level Security, and never put a service-role key or payment secret in this HTML file. The browser may contain only a public/anon key. Payment fulfilment must be verified by a trusted server-side function/webhook before granting paid items.

## Notes

- This game currently expects keyboard and mouse controls; the responsive layout does not add full touch controls.
- For best results, publish `index.html` at the repository root so the game opens at the site's root URL.
