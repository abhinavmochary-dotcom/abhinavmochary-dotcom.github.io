MOMO ARCADE — Android setup and publishing guide
================================================

WHAT'S INCLUDED
- index.html: homepage
- style.css: responsive dark neon design
- games.js: owner-managed game catalogue
- app.js: search, category filters, game player modal and fullscreen
- games/neon-dodge/: a small playable demo game

TEST ON ANDROID
1. Download and extract momo_arcade.zip using your phone's Files app.
2. Open https://github.com/ in Chrome and sign in or create an account.
3. Create a NEW PUBLIC repository named exactly: YOURUSERNAME.github.io
   Replace YOURUSERNAME with your GitHub username.
4. Open the repository, choose Add file > Upload files.
5. Upload the CONTENTS of the momo_arcade folder (not the outer folder).
   Make sure index.html is at the repository root.
6. Commit the uploaded files.
7. Open repository Settings > Pages.
8. Under Build and deployment, choose Deploy from a branch.
9. Select branch main and folder /(root), then Save.
10. Wait a few minutes and visit https://YOURUSERNAME.github.io/

HOW TO ADD YOUR OWN GAME
1. Your game should be a browser game (HTML5: HTML/CSS/JavaScript, or a web export).
2. Extract the game files on your phone.
3. In GitHub, open your repository and create a folder under games/.
   Example: games/my-new-game/
4. Upload that game's files into the folder. Its main file should be index.html.
5. Open games.js and tap the pencil/edit icon.
6. Add a new object inside the GAMES array, separated from the previous object by a comma:

{
  id: "my-new-game",
  title: "My New Game",
  category: "Puzzle",
  description: "A short description of my game.",
  emoji: "🧩",
  cover: "linear-gradient(135deg,#244a75,#51246f)",
  url: "games/my-new-game/index.html",
  mobile: true
}

7. Commit the change. GitHub Pages will update the website automatically.

IMPORTANT
- Use only games you created or have permission to publish.
- The game must support browser play. Windows .exe or Android .apk files cannot run inside this website.
- This first version has no public upload form, database, player accounts or payment system.
- Keep game folders and file paths exactly as written; URLs are case-sensitive.
- Some games may block iframe embedding. Such games need to be hosted/configured to allow embedding, or opened on their own page.
- GitHub Pages is static hosting; it does not provide private owner login or server-side upload protection. Only give repository edit access to people you trust.
- Free GitHub Pages is intended for public repositories on the free plan. Check current GitHub Pages limits and terms before publishing a large game library.
