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

TesterUp uses an AI model to read the photo and work out the answer. It works with any one of three providers, and you need an API key from the one you pick:

| Provider | Where to get a key | Billing |
|---|---|---|
| Anthropic (Claude) | platform.claude.com → Settings → API keys | Pay-as-you-go, separate from a Claude Pro plan |
| Google (Gemini) | aistudio.google.com → Get API key | Free tier with limits; Google may use free-tier content to improve its products |
| OpenAI (ChatGPT) | platform.openai.com → API keys | Pay-as-you-go, separate from a ChatGPT subscription |

1. Open TesterUp and tap the gear.
2. Choose the **AI provider**, paste its key, and pick a model.
3. Tap **Test Connection**, then **Save**.

Each provider keeps its own key, so you can save keys for all three and switch at any time. Keys are stored only on your device (browser local storage). They are never part of the files on GitHub.

## Using it

1. **Take Photo** of the question and all its choices, then drag the frame's corners or edges to select just the question and its answers, and tap **Use Photo**. For a dropdown, open the list first. Use **Add Another Photo** if the choices don't fit in one shot. Questions with no choices (fill in the blank, correct the sentence) work too.
2. **Get Answer** first works out what the question is really asking (the correct answer, the choice with a mistake, or « Aucun des choix offerts »), checks every choice against that, then shows the answer, the completed sentence, why it is right, the rule, and why the other choices are wrong.
3. Tap the choice you picked on the test to record your score.
4. **Next** clears the screen for the next question.
5. **End Test** shows your score, a breakdown by category and every question with its answer. **Share** sends the results to Notes, Mail and so on.
6. **Save Results** on the End Test screen asks for your name, adds the date and time automatically, and saves the test in TesterUp. You can also save a copy as a file (choose Save to Files in the share sheet). Open past tests with the folder button at the top.
7. **Quit** clears the test. iOS doesn't let web apps close themselves, so swipe up to leave.

### Timer

The timer in the middle of the top bar starts when you take the first photo of a test and stops when you tap **End Test** or **Quit**. Tap the pause button to pause it; it turns into a play triangle you tap to resume. If you tap **Resume** after ending a test, the timer picks up where it stopped. The total time appears on the results screen and in saved results.

### Settings

- **AI provider:** Anthropic (Claude), Google (Gemini) or OpenAI (ChatGPT).
- **AI model:** a short list of suggested models for each provider. Defaults are Claude Opus 5.5, Gemini 3.8 Flash and GPT-6.2 Sol. Tap **Load Models from Provider** to fetch the current model list for your key, which helps when providers release new models.
- **Explanation language:** English, Français, or bilingual.
- **Answer mode:** *Let me answer first* hides the answer until you tap your choice.

## Notes

- Each question costs a small API charge on your Anthropic account (about one image plus a short reply).
- Your in-progress test survives closing the app; it is cleared by Quit or New Test.
- After uploading a new version to GitHub, open Settings in TesterUp and tap **Refresh App** to load it.
- If you update the files on GitHub, change `CACHE` in `sw.js` to the new version (for example `testerup-V2`) so phones pick up the new version.
