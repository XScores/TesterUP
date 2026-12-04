# TesterUp

Photograph a Canadian French grammar, spelling, conjugation or vocabulary test question and get the correct answer with an explanation of the rule.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `testerup`).
2. Upload everything in this folder: `index.html`, `manifest.json`, `sw.js`, `README.md` and the `icons` folder.
3. In the repository go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. After a minute your app is live at `https://<your-username>.github.io/testerup/`.

## Install on your iPhone or iPad

1. Open the GitHub Pages link in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Launch TesterUp from the home screen icon. It runs full screen, in portrait or landscape.

## First launch

TesterUp uses Claude to read the photo and work out the answer, so it needs an Anthropic API key:

1. Get a key at https://console.anthropic.com (API Keys).
2. Open TesterUp, tap the gear, paste the key, tap **Test Connection**, then **Save**.

The key is stored only on your device (browser local storage). It is never part of the files on GitHub.

## Using it

1. **Take Photo** of the question and all its choices. For a dropdown, open the list first. Use **Add Another Photo** if the choices don't fit in one shot.
2. **Get Answer** shows the correct choice, the completed sentence, why it is right, the rule, and why the other choices are wrong.
3. Tap the choice you picked on the test to record your score.
4. **Next** clears the screen for the next question.
5. **End Test** shows your score, a breakdown by category and every question with its answer. **Share** sends the results to Notes, Mail and so on.
6. **Quit** clears the test. iOS doesn't let web apps close themselves, so swipe up to leave.

### Settings

- **AI model:** Opus 5.5 (default, most accurate), Sonnet 5.5 (faster) or Haiku 5.5 (fastest).
- **Explanation language:** English, Français, or bilingual.
- **Answer mode:** *Let me answer first* hides the answer until you tap your choice.

## Notes

- Each question costs a small API charge on your Anthropic account (about one image plus a short reply).
- Your in-progress test survives closing the app; it is cleared by Quit or New Test.
- If you update the files on GitHub, change `CACHE` in `sw.js` (for example `testerup-v1.0.1`) so phones pick up the new version.
