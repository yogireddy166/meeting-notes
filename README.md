# Meeting Notes

A single-page web app that records a meeting, turns speech into text and summarizes it for each person who spoke. It saves the result as a Google Doc in a **Meetings** folder in Google Drive, named `YYYY-MM-DD - Topic`.

Live app (private to the owner's claude.ai account): https://claude.ai/artifact/S2zLesG941gzxwyhDwjtBq

## Features
- Live voice-to-text (Chromium browsers / Chrome on Android), or keyboard-mic / pasted transcripts anywhere
- Tap a person's name while they talk to tag who said what
- Claude summary: overview, per-person points, decisions, action items, open questions
- Creates the Drive **Meetings** folder if missing, then a Google Doc with the summary and optional full transcript
- Draft transcript is kept on the device in case the page reloads

## How it runs
`index.html` is a claude.ai artifact page. It uses three artifact capabilities, which only work when the page is served from claude.ai:

| Capability | Used for |
|---|---|
| `dictation` | Speech to text |
| `sample` | Claude summarization |
| `mcp` → Google Drive (`search_files`, `create_file`) | Find/create the Meetings folder and the Doc |

Opened as a plain local file, the page loads but recording, summarizing and saving are unavailable.

## Install on a phone
- **Android:** open the artifact link in Chrome → ⋮ → Add to Home screen.
- **iPhone:** open it in Safari → Share → Add to Home Screen. Use the keyboard mic in the transcript box.

## Files
- `index.html`: the whole app (HTML, CSS, JS in one file)
