# REST API workshop in Python

A static web app for learning REST APIs: eight lessons, coding exercises checked in the browser, quizzes and a request playground. No server and no build step.

## Publish on GitHub Pages

1. Create a repository, for example `rest-api-workshop`.
2. Upload `index.html` (and this README) to the top level of the `main` branch.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
5. After a minute or two the site is at `https://<your-username>.github.io/rest-api-workshop/`.

On a free account the repository must be public. The published site can be opened by anyone with the address.

With git instead of the web upload, from inside this folder:

```bash
git init -b main
git add .
git commit -m "Add REST API workshop"
git remote add origin https://github.com/<your-username>/rest-api-workshop.git
git push -u origin main
```

## Run locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Good to know

- Python runs in the browser with [Pyodide](https://pyodide.org), downloaded from jsDelivr on the first run, so learners need an internet connection.
- `requests` and Flask inside the app are small practice stand-ins that cover what the lessons use.
- Progress and code drafts are saved in each learner's own browser.
