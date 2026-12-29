# Learn REST APIs in Python
 
An interactive web app that teaches REST APIs through short lessons, Python exercises that run in your browser and a practice API you can experiment with. Nothing to install.
 
**[Try it live](https://YOUR-USERNAME.github.io/learn-rest-api-python/)**
 
![Lesson page with a Python exercise that has passed its checks](screenshot.png)
 
## Features
 
- **8 lessons**, from "What is REST?" to authentication and paging
- **Coding exercises** checked in the browser, each with a model solution
- **A quiz question** in every lesson
- **Request playground** to send GET, POST, PUT, PATCH and DELETE requests and see them written in Python
- **Saved progress**, including your code drafts and quiz answers
- **Light and dark themes** that follow your system, with a layout that works on phones
 
## What you'll learn
 
| # | Lesson | You practise |
|---|--------|--------------|
| 1 | What is REST? | Fetching a resource with `requests` |
| 2 | HTTP methods | Creating and deleting resources |
| 3 | Status codes | Telling success, redirect, client and server errors apart |
| 4 | Calling APIs well | Handling a missing resource safely |
| 5 | Build a GET API | Writing Flask routes for a list and a single item |
| 6 | Create and validate | Returning `201` or `400` |
| 7 | Update and delete | Using `PATCH`, `DELETE`, `204` and `404` |
| 8 | Auth and paging | Checking a bearer token and reading `?limit=` |
 
Basic Python (functions, lists and dictionaries) is enough to start.
 
## How to use it
 
1. Read a lesson.
2. Write your code and select **Run and check**. The first run takes a few seconds while Python downloads.
3. If you get stuck, select **Show solution**. **Reset code** brings back the starter code.
 
| Keys | Action |
|------|--------|
| `Ctrl` or `Cmd` + `Enter` | Run and check |
| `Tab` | Indent by four spaces |
| `Esc`, then `Tab` | Leave the editor |
 
## Practice API
 
The playground simulates a small library API inside the page. It is not a real server, so `curl` and Postman cannot reach it.
 
| Method | Path | What it does | Success |
|--------|------|--------------|---------|
| `GET` | `/books` | List books. Filter with `?author=Austen` | `200` |
| `GET` | `/books/{id}` | Get one book | `200` |
| `POST` | `/books` | Add a book (`title` is required) | `201` |
| `PUT` | `/books/{id}` | Replace a book | `200` |
| `PATCH` | `/books/{id}` | Change some fields | `200` |
| `DELETE` | `/books/{id}` | Remove a book | `204` |
 
Errors are `400` (invalid body), `404` (unknown path or book) and `405` (method not allowed). Select **Restore data** to reset the books.
 
## Run it locally
 
```bash
git clone https://github.com/YOUR-USERNAME/learn-rest-api-python.git
cd learn-rest-api-python
python -m http.server 8000
```
 
Then open http://localhost:8000.
 
## Deploy to GitHub Pages
 
1. Push the files to the `main` branch of a public repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then **Save**.
 
The site appears at `https://YOUR-USERNAME.github.io/learn-rest-api-python/` after a minute or two.
 
## How it works
 
The app is a single HTML file with no build step.
 
```text
index.html       lessons, styles, exercise checker and practice API
screenshot.png   image used in this README
.nojekyll        optional; tells GitHub Pages to serve files as they are
```
 
- Python runs in the browser with [Pyodide](https://pyodide.org), loaded from jsDelivr.
- `requests` and Flask are small stand-ins written for these lessons, not the real libraries.
- Your code and progress stay in your browser's local storage.
 
### What the stand-ins support
 
- **requests:** `get`, `post`, `put`, `patch` and `delete` with `params`, `json`, `headers` and `timeout`. Responses have `status_code`, `ok`, `text`, `json()` and `raise_for_status()`.
- **Flask:** route decorators, `<name>` and `<int:name>` path variables, `request.args`, `request.headers`, `request.get_json()`, `jsonify`, `abort` and `app.test_client()`.
 
### Limitations
 
- Running exercises needs a connection that can reach jsDelivr.
- An endless loop freezes the tab. Reload the page; your code is saved.
 
## Add a lesson
 
Lessons live in the `L` array in `index.html`. Add an object like this:
 
```js
{
  id: "headers",                 // used in the address: #headers
  t: "Headers",                  // lesson title
  h: `<p>Lesson text</p>`,       // lesson content as HTML
  task: "Print the word ok.",    // exercise instructions
  start: `# your code`,          // starter code
  sol: `print("ok")`,            // model solution
  chk: `assert "ok" in out, "print ok"`,   // Python checks
  q: ["Question?", ["A", "B", "C"], 1, "Why B is right."]  // 1 = second option
}
```
 
The `chk` code runs after the learner's code. It can use `ns` (their variables and functions), `out` (printed text), `DB` (the books) and `LOG` (requests sent). The page header says "Eight lessons", so update that text too.
 
## Where to go next
 
- [Requests documentation](https://requests.readthedocs.io/)
- [Flask documentation](https://flask.palletsprojects.com/)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
 
