# 🎮 Othello Nexus

Welcome to **Othello Nexus** — a premium, client-driven multiplayer Othello (Reversi) arena running completely in your browser.

## 🚀 Easy GitHub Pages Deployment (2 Simple Steps)

This game is build-free and static, meaning you can host it directly on **GitHub Pages** for free.

### Step 1: Create a GitHub Repository
1. Log into your GitHub account.
2. Create a new repository (e.g., `othello-nexus`).
3. Set the repository visibility to **Public**.
4. Upload all files contained inside this ZIP archive directly to your main branch (drag & drop `index.html` and `.github` folder into the upload files view).

### Step 2: Turn on GitHub Pages
1. Go to your repository settings page on GitHub.
2. Select the **Pages** tab on the left-hand navigation sidebar.
3. Under **Build and deployment -> Source**, select **Deploy from a branch**.
4. Under **Branch**, select `main` (or `master`) and `/root` folder.
5. Click **Save**.

Your game will live-deploy in seconds! You can view your live URL at the top of the Pages tab.

---

## 🛠️ Included CI/CD Automatic Deployment Workflows
We have pre-configured a **GitHub Actions Workflow** inside this package (`.github/workflows/deploy.yml`). 
Whenever you make updates or commit new files to the `main` branch, GitHub Actions will automatically rebuild and deploy your pages!
