# GitHub Profile README Setup Guide

This guide walks you through activating your animated GitHub profile repository and running the automated contribution snake workflow.

---

## 1. Repository Naming Rule
GitHub displays your profile README only when the repository name matches your GitHub username exactly:
- **Repository Name:** `simrangupta2105` (Case-insensitive, e.g., `Simrangupta2105/simrangupta2105` or `simrangupta2105/simrangupta2105`)
- **Visibility:** Must be **Public**
- **Default Branch:** `main`

---

## 2. Push Local Files to GitHub
From your repository root, stage, commit, and push all files:

```bash
git add .
git commit -m "feat: launch custom animated SVG profile with snake action"
git push -u origin main
```

---

## 3. Enable Workflow Permissions & Run Snake Animation
The contribution snake workflow (`.github/workflows/snake.yml`) needs write permissions to push generated SVG animations to the `output` branch.

1. Go to your repository on GitHub: `https://github.com/simrangupta2105/simrangupta2105`
2. Click **Settings** (top navigation bar).
3. In the left sidebar, click **Actions** $\to$ **General**.
4. Scroll down to **Workflow permissions**.
5. Select **Read and write permissions**, then click **Save**.
6. Switch to the **Actions** tab in your repository.
7. Click **Generate Contribution Snake Animation** in the left workflow list.
8. Click **Run workflow** $\to$ **Run workflow**.

Once complete (takes ~30 seconds), an `output` branch will automatically be created containing your custom snake SVGs, which seamlessly render in your profile's `<picture>` block.

---

## 4. Local SVG Animation Preview
All custom SVGs (`header.svg`, `terminal.svg`, `divider.svg`, `card-*.svg`) are pure, self-contained SVG+SMIL/CSS files. You can preview them locally in any modern browser:

### Option A: Double-Click or Open via Browser
Simply drag and drop any file inside the `assets/` folder into Google Chrome, Microsoft Edge, Firefox, or Safari:
```bash
# Windows PowerShell
Start-Process "assets/header.svg"
Start-Process "assets/terminal.svg"
Start-Process "assets/divider.svg"
```

### Option B: Local VS Code / Live Server
Right-click on `README.md` in VS Code and select **Open Preview** (`Ctrl + Shift + V`). All SVGs will animate natively.

---

## 5. Contact Placeholders
To link your actual accounts, replace the placeholders in `README.md`:
- `https://www.linkedin.com/in/YOUR-LINKEDIN`
- `mailto:YOUR-EMAIL@gmail.com`
