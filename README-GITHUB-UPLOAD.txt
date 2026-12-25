PUBLISH ASTRAL.IO ON GITHUB PAGES

This package is prepared for the GitHub Pages website.

FILES TO PUT IN THE ROOT OF YOUR GITHUB REPOSITORY
- index.html
- aurora-galaxy.png

UPLOAD STEPS
1. Download and extract Astral.io-GitHub-Upload.zip.
2. Open your GitHub repository (for example, astral-io).
3. Select Add file > Upload files.
4. Drag index.html and aurora-galaxy.png from the extracted folder into the upload area.
5. If GitHub says index.html already exists, replace/update it. Keep the filename exactly index.html.
6. Scroll down and choose Commit changes.
7. Open Settings > Pages. Set Source to Deploy from a branch, Branch to main, and Folder to /(root). Save if these are not already selected.
8. Wait for the Pages deployment to finish, then open the Visit site link.
9. Hard-refresh the page (Ctrl+Shift+R) if the older version remains cached.

IMPORTANT
- Do not upload the ZIP itself as the website. Extract it first.
- index.html and aurora-galaxy.png must be next to each other in the repository root.
- The browser game imports Three.js from jsDelivr, so players need an internet connection.
- Survival is a single-player browser mode.
- BedWars starts a local bot-practice match on GitHub Pages. Live multiplayer requires a separately hosted WebSocket server and is not enabled by this static upload alone.
- Some other mode tiles are still marked Coming Soon.
