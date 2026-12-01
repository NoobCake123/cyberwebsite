# John Kong cybersecurity portfolio

Static HTML/CSS/JS. No build or dependencies. Serve this directory through your existing host (or locally with `python -m http.server 8000`).

## Publish content

1. In GitHub, upload your PDF, PPTX, screenshot or project file into `uploads/` using Add file → Upload files.
2. Edit `content.json` and add an entry to the array using this example (replace the example filename with an actual uploaded file):
```json
{
  "type": "presentation",
  "title": "Network Security",
  "description": "A short introduction.",
  "date": "2026-11-30",
  "tags": ["Networking", "Security"],
  "body": "Write your longer explanation here.",
  "links": [{"label": "View slides (PDF)", "url": "uploads/network-security.pdf"}]
}
```
Types: project, presentation, post. Separate entries with commas. Links and body are optional. PDFs open in the browser; other files depend on browser support. Commit changes to the publishing branch. The website reads the archive automatically.

GitHub permissions protect publishing; visitors cannot edit content through the public site. All committed content is public. No website-side admin authentication or direct upload UI is included yet; this avoids exposing credentials or requiring a separate backend.

## Deployment

Merge the pull request only after review. Keep the existing hosting/domain setup. If using GitHub Pages, verify Settings → Pages points to the intended branch/root and preserve any existing custom-domain configuration. No DNS changes are required by this code.
