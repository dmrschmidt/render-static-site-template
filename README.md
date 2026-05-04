# render-static-site-template

A minimal GitHub template repository for deploying a static website to [Render.com](https://render.com). It ships with a "Hello World" `index.html` and a ready-to-use `render.yaml` Blueprint file so you can go from zero to a live static site in minutes.

---

## Table of Contents

- [What's included](#whats-included)
- [Using this repo as a GitHub Template](#using-this-repo-as-a-github-template)
- [Deploying to Render.com](#deploying-to-rendercom)
  - [Option A – Blueprint (render.yaml)](#option-a--blueprint-renderyaml)
  - [Option B – Manual setup via the Render dashboard](#option-b--manual-setup-via-the-render-dashboard)
- [Customising the site](#customising-the-site)
- [render.yaml reference](#renderyaml-reference)

---

## What's included

| File | Purpose |
|------|---------|
| `index.html` | Starter "Hello World" HTML page – replace with your own content |
| `render.yaml` | Render Blueprint that describes the static site service |

---

## Using this repo as a GitHub Template

This repository is set up as a **GitHub Template**, which means you can create a new repository that is pre-populated with all its files in one click – no forking, no manual copying.

### Steps

1. **Open the template on GitHub**
   Navigate to <https://github.com/dmrschmidt/render-static-site-template>.

2. **Click "Use this template"**
   You will find the green **"Use this template"** button near the top-right of the repository page (next to the "Code" button).

3. **Create your new repository**
   - Choose an **Owner** (your personal account or an organisation).
   - Enter a **Repository name** for your project.
   - Select **Public** or **Private** visibility.
   - Click **"Create repository from template"**.

4. **Clone your new repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

5. **Start building**
   Replace the contents of `index.html` (and add any other HTML, CSS, JS, or asset files you need) and push your changes.

> **Tip:** If you want to make your *own* repository usable as a template in the future, go to **Settings → General** and tick **"Template repository"**.

---

## Deploying to Render.com

### Option A – Blueprint (render.yaml)

A **Render Blueprint** lets you define your entire infrastructure as code inside `render.yaml`. When you connect the repository to Render, all services declared in that file are created automatically.

#### Prerequisites

- A free [Render account](https://dashboard.render.com/register).
- Your repository must be pushed to GitHub (or GitLab).

#### Steps

1. **Log in to the Render dashboard**
   Go to <https://dashboard.render.com>.

2. **Create a new Blueprint**
   - Click **"New +"** in the top navigation bar.
   - Select **"Blueprint"** from the dropdown menu.

3. **Connect your repository**
   - If this is your first time, Render will ask you to authorise access to GitHub/GitLab.
   - Search for and select the repository you created from this template.
   - Click **"Connect"**.

4. **Review the services**
   Render will parse `render.yaml` and display a preview of the services it will create. You should see one **Static Site** service named `render-static-site-template` (or whatever you renamed it to in `render.yaml`).

5. **Apply the Blueprint**
   Click **"Apply"**. Render will provision the static site, pull your code, and deploy it.

6. **Visit your live site**
   Once the deployment is complete, Render will provide a URL such as `https://render-static-site-template.onrender.com`. Click it to see your site live.

#### Subsequent deployments

Every `git push` to your connected branch will trigger a new automatic deployment. No manual action is required.

---

### Option B – Manual setup via the Render dashboard

If you prefer to configure the service through the UI rather than using the Blueprint file:

1. Log in to <https://dashboard.render.com>.
2. Click **"New +"** → **"Static Site"**.
3. Connect your GitHub/GitLab repository.
4. Fill in the settings:
   | Setting | Value |
   |---------|-------|
   | **Name** | Your site name |
   | **Branch** | `main` (or your default branch) |
   | **Build Command** | *(leave empty – no build step needed)* |
   | **Publish Directory** | `.` |
5. Click **"Create Static Site"**.

---

## Customising the site

- **Replace `index.html`** with your own HTML, or add a full project (React, Vue, plain HTML/CSS/JS, etc.).
- **Change the publish path** – if your build tool outputs files to a subdirectory (e.g. `dist/` or `build/`), update `staticPublishPath` in `render.yaml` and the Publish Directory setting accordingly.
- **Add a build command** – for projects that require a build step, add a `buildCommand` key to `render.yaml`:
  ```yaml
  services:
    - type: web
      name: my-static-site
      env: static
      buildCommand: npm run build
      staticPublishPath: dist
  ```
- **Custom domain** – in the Render dashboard, go to your service → **Settings → Custom Domains** and follow the instructions to point your own domain to the site.

---

## render.yaml reference

```yaml
services:
  - type: web          # Declares a web service
    name: render-static-site-template  # Display name in the Render dashboard
    env: static        # Tells Render this is a static site (no server process)
    staticPublishPath: .  # Directory whose contents are served (relative to repo root)
```

For the full list of supported keys and their descriptions, see the official [Render Blueprint specification](https://render.com/docs/blueprint-spec).

---

## License

This template is released into the public domain. Do whatever you want with it.
