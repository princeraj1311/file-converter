# Blackbox Convert

A browser-based file converter for images, PDFs, documents, spreadsheets, text, JSON, audio, and video.

> Files are converted in the user's browser. This project does not run an application upload endpoint. However, the current HTML loads fonts and conversion libraries from third-party CDNs, so CDN providers can receive ordinary network/request metadata. See [Privacy and third-party requests](#privacy-and-third-party-requests).

## Features

- Drag-and-drop or file picker
- Image, PDF, document, spreadsheet, text, and JSON conversion
- Audio conversion with ffmpeg.wasm
- Video conversion with ffmpeg.wasm
- 30 MB maximum for each audio or video file
- Output save/download controls
- Responsive dark interface

## Repository contents

For the current app, upload:

- `index.html` - the complete application
- `README.md` - project documentation

Do not upload personal test media, converted output files, API keys, `.env` files, or editor/OS folders (for example `.DS_Store`). No build output or `node_modules` directory is required.

The ffmpeg and other conversion dependencies are loaded by the page at runtime; this repository does not need a package manifest unless they are later bundled locally.

## Run locally

From the project directory:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser.

You can also open `index.html` directly in many browsers, but a local HTTP server is recommended for module, worker, and Cross-Origin Isolation behavior.

## Publish on GitHub Pages

1. Create a repository on GitHub.
2. Upload `index.html` and `README.md` to the repository root (or use Git from the project directory).
3. In the repository, open **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the branch that contains `index.html` (normally `main`) and the `/ (root)` folder.
6. Save and wait for GitHub Pages to publish the site.

GitHub Pages will provide a public URL. Anyone using that URL can access the app; do not include private files or secrets in the repository.

### Optional Git commands

If Git is not already initialized:

```bash
cd /path/to/file-converter
git init
git add index.html README.md
git commit -m "Add file converter"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` with the GitHub repository values.

If a `.gitignore` is added later, exclude only local/editor and generated files:

```gitignore
.DS_Store
.env
.env.*
node_modules/
dist/
*.log
```

Do not add converted user files or test media unless they are intentionally public and licensed for distribution.

## Deploying to Netlify

This static page can remain deployed on Netlify. For a Netlify deployment based on this repository:

- **Build command:** leave empty
- **Publish directory:** `.` or the directory containing `index.html`
- **Package/dependency installation:** not required for the current single-file setup

If Netlify or GitHub Pages has an existing deployment, add or update the repository rather than uploading the repository's `.git` metadata.

## ffmpeg.wasm

The page loads ffmpeg.wasm at runtime for audio and video conversion. Supported codecs and successful conversion depend on the browser, the ffmpeg build, available memory, and source file encoding.

The UI and conversion code enforce a 30 MB maximum for audio and video inputs. Conversion of a file larger than 30 MB is not offered.

For large or complex media, browser memory and worker limits can cause failures. Running ffmpeg in a web worker and using a locally hosted, appropriately sized core build may be required for reliable deployments.

## Privacy and third-party requests

The current page may request resources from Google Fonts and public CDNs. This can reveal request metadata such as the user's IP address and user agent to those providers. The app itself is intended to process files locally, and it should not upload file contents to an application conversion server.

For a stronger privacy deployment:

- Self-host the fonts, scripts, ffmpeg core, and ffmpeg WebAssembly files on the same origin.
- Remove analytics, trackers, and third-party widgets.
- Configure HTTPS and appropriate CSP/security headers.
- Audit the browser Network panel to verify that file contents are not sent in requests.
- State a precise privacy promise rather than guaranteeing absolute anonymity.

Browser extensions, operating systems, backups, hosting/CDN providers, and local downloads remain outside application control.

## Browser support

Modern desktop and mobile browsers are recommended. Some codecs, WASM loading modes, SharedArrayBuffer requirements, memory limits, and download behavior differ by browser and hosting configuration.

If ffmpeg fails to load, check the browser console and Network panel for blocked CDN, WASM MIME-type, CORS, CSP, or HTTPS issues.

## Security

- Never commit secrets or credentials.
- Pin dependencies and periodically review CDN packages.
- Use HTTPS.
- Use an appropriate Content Security Policy and test it with ffmpeg, workers, WASM, blob URLs, and downloads.
- Test uploads/conversions with non-sensitive files.
