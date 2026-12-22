# MkDocs Guide — Build and Deploy Your Documentation

## What is MkDocs?

MkDocs is a **static site generator** specifically designed for building project documentation. It converts Markdown files into a beautiful, responsive HTML website.

**Key features:**
- Write documentation in simple Markdown
- Beautiful themes (you're using Material Design)
- Fast local development server
- One-command deployment to GitHub Pages
- Full-text search built-in
- Offline-friendly

---

## How MkDocs Works

### The Workflow

```
Your Markdown Files (docs/*.md)
           ↓
      MkDocs Build Process
           ↓
      HTML/CSS/JS Website (site/)
           ↓
      GitHub Pages (or any web server)
```

**Step by step:**
1. You write content in Markdown files in the `docs/` folder
2. MkDocs reads the configuration from `mkdocs.yml`
3. MkDocs converts Markdown → HTML
4. The result is a complete website ready to serve
5. GitHub Actions automatically deploys it on every `push` to `main`

---

## Local Setup & Testing

### 1. Install Dependencies

```bash
# Install Python packages listed in requirements.txt
pip install -r requirements.txt
```

Your `requirements.txt` currently has:
```
mkdocs
mkdocs-material
mkdocs-pdf
```

### 2. Start Local Development Server

```bash
# Run from the repo root directory
mkdocs serve
```

You'll see output like:
```
INFO     -  Building documentation...
INFO     -  Cleaning site directory
INFO     -  Documentation built in X seconds
INFO     -  [XX:XX:XX] Watching paths for changes: ['docs', 'mkdocs.yml']
INFO     -  [XX:XX:XX] Serving on http://127.0.0.1:8000/
```

**Open your browser:** `http://localhost:8000`

The server **auto-reloads** when you edit Markdown files. Perfect for live editing!

### 3. Build for Production

```bash
# Generate the final HTML site
mkdocs build
```

This creates a `site/` folder with all the static HTML files ready to deploy.

---

## Understanding Your Configuration

Your `mkdocs.yml` file controls everything:

```yaml
site_name: My Docs                    # Website title
site_description: Personal offline documentation
site_author: Your Name

theme:
  name: material                      # Material Design theme
  font: false                         # Offline-friendly (no Google Fonts)
  
nav:                                  # Left sidebar navigation
  - Home: index.md
  - Yocto UDM:
    - Day 01 — ...: Yocto/YoctoUDM/day01_...md
    - Day 02 — ...: Yocto/YoctoUDM/day02_...md
  - bootlin:
    - source - bootlin: bootlin/source.md
```

### Key Parts:

| Part | Purpose |
|------|---------|
| `nav` | Defines the sidebar menu structure |
| `theme` | Styling and UI options |
| `markdown_extensions` | Enables Markdown features (tables, code highlighting, etc.) |
| `plugins` | Additional functionality (search, PDF export) |
| `watch` | Directories to monitor during development |

---

## Writing Documentation

### File Structure

```
docs/
├── index.md                    # Homepage
├── MkDocsGuide.md             # This file
├── Yocto/
│   └── YoctoUDM/
│       ├── day01_...md
│       ├── day02_...md
│       └── ...
├── bootlin/
│   └── source.md
└── Principle/
    ├── foundation.md
    └── Principle.md
```

### Basic Markdown

```markdown
# Heading 1 (Page Title)

## Heading 2 (Section)

### Heading 3 (Subsection)

**Bold text** and *italic text*

- Bullet list
- Another item

1. Numbered list
2. Second item

[Link text](https://example.com)

```code block
print("code")
```

| Column 1 | Column 2 |
|----------|----------|
| Data     | Data     |
```

### Advanced Features (Enabled in Your Config)

**Code highlighting:**
```python
def hello():
    print("Hello, World!")
```

**Tables:**
| Feature | Supported |
|---------|-----------|
| Yes     | ✅        |

**Admonitions (note boxes):**
```markdown
!!! note
    This is a note box

!!! warning
    This is a warning

!!! tip
    This is helpful information
```

**Task lists:**
```markdown
- [x] Completed task
- [ ] Todo item
```

---

## Deployment to GitHub Pages

### Automatic Deployment (What You Have)

Your `.github/workflows/deploy-docs.yml` automatically:

1. **Triggers on:** Push to `main` branch
2. **Steps:**
   - Checks out your code
   - Sets up Python
   - Installs dependencies (`pip install -r requirements.txt`)
   - Builds and deploys with: `mkdocs gh-deploy --force`

### How It Works

```yaml
on:
  push:
    branches:
      - main              # Runs when you push to main
  workflow_dispatch       # Can also run manually from GitHub UI
```

### Manual Deployment (From Your Machine)

```bash
# Build and deploy to GitHub Pages in one command
mkdocs gh-deploy --force
```

This:
- Builds the site
- Pushes it to the `gh-pages` branch
- GitHub automatically serves it as a website

### View Your Deployed Site

After deployment, your site is available at:
```
https://<your-github-username>.github.io/<repo-name>
```

For you: `https://tunght18.github.io/allUserDoc/` (or whatever your repo name is)

---

## Common Workflows

### 1. Add a New Page

```bash
# 1. Create the markdown file
touch docs/NewPage.md

# 2. Edit it with content
echo "# My New Page" > docs/NewPage.md

# 3. Add to mkdocs.yml nav section
# (Edit mkdocs.yml and add: - New Page: NewPage.md)

# 4. Test locally
mkdocs serve

# 5. Commit and push
git add docs/NewPage.md mkdocs.yml
git commit -m "Add new documentation page"
git push origin main
# GitHub Actions automatically deploys!
```

### 2. Add a New Section with Nested Pages

```yaml
nav:
  - Home: index.md
  - My New Section:        # New section in sidebar
    - Page 1: MySection/page1.md
    - Page 2: MySection/page2.md
```

### 3. Test Before Publishing

```bash
# Terminal 1: Start dev server
mkdocs serve

# Terminal 2: Edit files
# Browser automatically updates!
```

---

## Troubleshooting

### "Command not found: mkdocs"

```bash
# Install dependencies
pip install -r requirements.txt
```

### Changes not showing locally?

```bash
# Stop mkdocs serve (Ctrl+C)
# Restart it
mkdocs serve
```

### Build errors?

```bash
# Clean and rebuild
rm -rf site/
mkdocs build
```

### Deploy not working?

Check your GitHub repository settings:
1. Go to **Settings** → **Pages**
2. Select **Source: Deploy from a branch**
3. Select **Branch: gh-pages** and **/ (root)**
4. Ensure workflow has permissions to write (check `.github/workflows/deploy-docs.yml`)

---

## Quick Reference

| Task | Command |
|------|---------|
| Install dependencies | `pip install -r requirements.txt` |
| Start dev server | `mkdocs serve` |
| Build HTML | `mkdocs build` |
| Deploy to GitHub Pages | `mkdocs gh-deploy --force` |
| Check help | `mkdocs --help` |

---

## Tips for Your Setup

✅ **Good practices:**
- Keep documentation close to your code
- Commit `mkdocs.yml` and `docs/` folder to git
- Use descriptive file names
- Organize with folders for large projects
- Add navigation entries for all pages

✅ **Your current setup:**
- Offline-friendly theme (no external font CDN)
- Material Design provides excellent UX
- PDF export capability included
- Automatic search indexing
- GitHub Pages deployment is free

---

## Next Steps

1. **Local testing:** Run `mkdocs serve` and open `http://localhost:8000`
2. **Edit content:** Modify Markdown files in `docs/`
3. **Add pages:** Create new `.md` files and update `mkdocs.yml`
4. **Deploy:** Push to `main` — GitHub Actions handles the rest!
5. **Share:** Get your deployed link from GitHub Pages settings

---

## Resources

- **Official MkDocs:** https://www.mkdocs.org
- **Material Theme:** https://squidfunk.github.io/mkdocs-material
- **Markdown Guide:** https://www.markdownguide.org
