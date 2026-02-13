# UrbanThread Clothing Website

A modern, responsive clothing storefront landing page built with HTML and CSS.

## Open this project in VS Code

### Option 1: From terminal

```bash
cd /workspace/delta-demo
code .
```

### Option 2: From VS Code UI

1. Open VS Code.
2. Click **File → Open Folder...**
3. Select `/workspace/delta-demo`.

---

## Run locally (recommended)

From the project root (`/workspace/delta-demo`):

```bash
python -m http.server 8000
```

Then open:

- `http://localhost:8000`
- or `http://127.0.0.1:8000`

> If the browser still says **Not Found**, open `http://localhost:8000/index.html` directly.

---

## Why you might see “Not Found” in Preview

Most common causes:

1. You started the server in the wrong folder.
   - Fix: run `pwd` and make sure it is `/workspace/delta-demo` before running the server.
2. Preview is pointing to the wrong URL/path.
   - Fix: use `/index.html` explicitly.
3. Server is not running.
   - Fix: restart with `python -m http.server 8000`.

Quick check:

```bash
pwd
ls
```

You should see `index.html` and `styles.css` in the output.
