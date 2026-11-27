# Melika Chiha - Game Dev Portfolio (PSP edition)

An interactive portfolio built as a pink Sony PSP. Open the page, press power on, and browse
Who Am I, Game, VR, AR, Labib.exe, Music and Contact from the console menu.

## Projects
- **Straight From The Underground**: card strategy game prototype (Unreal Engine)
- **VR Car Training Simulator**: VR Smart Station for Embedded World 2026 (Unity, Meta Quest 3)
- **AR Automotive App**: AR training app for the SEBN TN factory (Unity, Vuforia, iPad)
- **Labib.exe**: horror game in pre-production (Unreal Engine), made with a friend

## Controls
- D-pad or arrow keys: move / scroll  |  X or Enter: select  |  O or Esc: back
- Left / Right: jump between sections  |  VOL + / VOL -: volume
- Works with mouse and touch too. Best on a desktop or a phone held sideways.

## Publish it on GitHub Pages
1. Create a new **public** repository on GitHub (GitHub Pages needs a public repo on a free account).
2. Upload everything in this folder to the repository root: `index.html`, `.nojekyll`,
   `README.md` and the whole `assets` folder (drag and drop works on github.com).
3. Open **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After about a minute your site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
   Send that link to your teacher.

Using git instead:
```
git init
git add .
git commit -m "Portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/REPOSITORY-NAME.git
git push -u origin main
```

## Folder contents
```
index.html      the whole site (text, images and code)
assets/
  game-demo.mp4 Straight From The Underground gameplay
  vr-demo.mp4   VR demo
  ar-demo.mp4   AR demo
  psp-body.webp the PSP console image
.nojekyll       tells GitHub Pages to serve the files as they are
```

## Editing the content
Open `index.html` and search for these names near the top of the script:
`const ME=` (name and email), `const SFTU` (game), `const VR`, `const ART` (AR), `const LAB` (Labib.exe),
`const TRACKS` (music list), `const VIDEOS` (video files).

## Notes
- Music: the player lists the songs that inspire the work, with a short note on each, and opens the
  Spotify playlist. The song audio is not included in this repository because the recordings belong to
  their artists. The PSP boot sound is a short chime generated in the browser.
- The page needs an internet connection for the Google Fonts it uses.
- Contact: the email button opens a Gmail compose tab and the WhatsApp button opens a chat.
"# portfolio-psp" 
