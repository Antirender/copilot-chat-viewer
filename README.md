# Copilot Chat Viewer

A lightweight, browser-based viewer for Copilot chat export files (`.json`).

## Features

- Load conversations from local JSON files
- Drag and drop JSON files into the page
- Auto-load default files from `chat/` if available
- Search and filter messages by role (`user`, `assistant`, `system`, `tool`)
- Multiple visual styles and light/dark mode
- Export conversation as plain text or HTML
- View raw JSON in-app
- Preferences saved in browser storage

## Project Structure

```text
.
|- index.html
|- README.md
|- chat/
|  |- chat.json
|  |- chat2.json
```

## Run Locally

Because browsers restrict `fetch()` under `file://`, run a local static server:

```bash
# from project root
python3 -m http.server 8000
```

Open:

```text
http://localhost:8000
```

## Usage

1. Open the page in your browser.
2. The app attempts to auto-load JSON files from `chat/`.
3. Or click `+ Upload` to import one or more JSON files.
4. Use search, role chips, and tabs to explore conversations.

## Notes

- Chat files are processed locally in your browser.
- No backend is required.

## Publish To GitHub

If you have GitHub CLI (`gh`) installed and authenticated:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
gh repo create copilot-chat-viewer --public --source=. --remote=origin --push
```

If the repository already exists on GitHub:

```bash
git remote add origin <YOUR_GITHUB_REPO_URL>
git branch -M main
git push -u origin main
```
