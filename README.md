# Meeting Notes

## ▶ [Open the app](https://yogireddy166.github.io/meeting-notes/)
**https://yogireddy166.github.io/meeting-notes/**: open on your phone in Chrome, then ⋮ → Install app.

A phone-friendly web app that records a meeting, turns speech into text and summarizes it for each person who spoke. It saves the result as a Google Doc in a **Meetings** folder in your Google Drive, named `YYYY-MM-DD - Topic`.

## Files
| File | What it is |
|---|---|
| `index.html` | **Standalone app.** Runs on any web host (GitHub Pages). Signs in to Google itself and saves to Drive. |
| `manifest.json`, `icon.svg` | Lets the app install to a phone home screen |
| `claude-artifact.html` | The claude.ai artifact version (works only when served from claude.ai) |

## Features
- Live speech to text in English, Telugu or Hindi (Chrome on Android, Chrome/Edge on desktop, Safari on iPhone), or keyboard mic / pasted transcript
- Summary in English, Telugu, or English + Telugu
- Tap a person's name while they talk to tag who said what
- AI summary: overview, per-person points, decisions, action items, open questions (Claude or Gemini)
- Creates the Drive **Meetings** folder if missing, then a Google Doc with the summary and optional full transcript

## One-time setup

### 1. Publish with GitHub Pages
Settings → Pages → Source: **Deploy from a branch** → Branch **main**, folder **/ (root)** → Save.
The app goes live at `https://yogireddy166.github.io/meeting-notes/`.
Note: GitHub Pages on a free account requires the repo to be **public** (Settings → General → Danger Zone → Change visibility). No keys are stored in the code.

### 2. Google OAuth Client ID (for saving to Drive)
1. Go to https://console.cloud.google.com/ → create a project (e.g. "Meeting Notes").
2. **APIs & Services → Library** → enable **Google Drive API**.
3. **APIs & Services → OAuth consent screen** → External → fill app name and your email → add yourself under **Test users**.
4. **APIs & Services → Credentials → Create credentials → OAuth client ID** → type **Web application**.
   - Authorized JavaScript origins: `https://yogireddy166.github.io`
5. Copy the Client ID (ends in `.apps.googleusercontent.com`).

The app uses the `drive.file` scope: it can only see and edit files it creates, not the rest of your Drive.

### 3. AI API key (for summaries)
- **Claude:** https://console.anthropic.com/ → API Keys → Create key
- **Gemini (free tier):** https://aistudio.google.com/app/apikey → Create API key

### 4. Enter settings in the app
Open the app → **Settings** → paste the Client ID, choose the AI and paste its key → **Save settings**. Settings stay in that browser only.

## Install on a phone
- **Android:** open the Pages link in Chrome → ⋮ → **Install app** / **Add to Home screen**
- **iPhone:** open it in Safari → Share → **Add to Home Screen**

## Using it
1. Add the people in the meeting.
2. Tap the mic. Tap a person's name when they start talking.
3. Tap **Summarize meeting**.
4. Tap **Save to Drive › Meetings**. The first save asks you to sign in with Google.
