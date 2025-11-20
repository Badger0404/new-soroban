# Cloudflare Pages Deployment Guide

This guide explains how to deploy the Soroban Mental Arithmetic application to Cloudflare Pages. Cloudflare Pages is an excellent choice for this project as it offers free hosting for static sites, global CDN, and automatic deployments from Git.

## Prerequisites

1.  **GitHub Account**: You need a GitHub account to host your code.
2.  **Cloudflare Account**: You need a Cloudflare account (free tier is sufficient).
3.  **Git Installed**: Ensure Git is installed on your computer.

## Step 1: Push Your Code to GitHub

If you haven't already, you need to push your project to a GitHub repository.

1.  **Initialize Git** (if not already done):
    ```bash
    git init
    ```

2.  **Add files**:
    ```bash
    git add .
    ```

3.  **Commit changes**:
    ```bash
    git commit -m "Initial commit"
    ```

4.  **Create a new repository on GitHub**:
    *   Go to [GitHub](https://github.com) and create a new repository.
    *   Name it `soroban-app` (or whatever you prefer).
    *   Do **not** initialize with README, .gitignore, or license (we already have them).

5.  **Push to GitHub**:
    *   Copy the commands provided by GitHub for "…or push an existing repository from the command line".
    *   It will look something like this:
    ```bash
    git remote add origin https://github.com/YOUR_USERNAME/soroban-app.git
    git branch -M main
    git push -u origin main
    ```

## Step 2: Deploy to Cloudflare Pages

1.  **Log in to Cloudflare Dashboard**:
    *   Go to [dash.cloudflare.com](https://dash.cloudflare.com) and log in.

2.  **Go to Workers & Pages**:
    *   In the sidebar, click on **Workers & Pages**.
    *   Click on **Create application**.
    *   Switch to the **Pages** tab.
    *   Click **Connect to Git**.

3.  **Connect GitHub Account**:
    *   If prompted, authorize Cloudflare to access your GitHub account.
    *   Select the repository you just created (`soroban-app`).
    *   Click **Begin setup**.

4.  **Configure Build Settings**:
    *   **Project name**: `soroban-app` (or your preference).
    *   **Production branch**: `main`.
    *   **Framework preset**: Select **Next.js (Static HTML Export)**.
        *   *Note: If you don't see "Next.js (Static HTML Export)", select "Next.js" and ensure the output directory is set to `out`.*
    *   **Build command**: `npm run build`
    *   **Build output directory**: `out`
    *   **Environment variables**: (Optional, none needed for basic setup).

5.  **Deploy**:
    *   Click **Save and Deploy**.

Cloudflare will now clone your repository, install dependencies, build the project, and deploy it to their global network.

## Step 3: Verify Deployment

Once the build is complete (usually takes 1-2 minutes), you will see a **Success** message and a URL (e.g., `https://soroban-app.pages.dev`).

Click the link to visit your live application!

## Step 4: Custom Domain (Optional)

If you want to use your own domain (e.g., `www.yourdomain.com`):

1.  Go to your Pages project in Cloudflare Dashboard.
2.  Click on the **Custom domains** tab.
3.  Click **Set up a custom domain**.
4.  Enter your domain name and follow the instructions to update your DNS records.

## Troubleshooting

*   **Build Failed**: Check the "Build logs" in Cloudflare. Common issues include:
    *   Missing dependencies (ensure `package.json` is correct).
    *   Linting errors (we've disabled build-time linting to prevent this, but check local `npm run lint`).
    *   Incorrect output directory (must be `out`).
*   **404 Errors**: Ensure your `next.config.js` has `output: 'export'` and `trailingSlash: true` (we have configured this).

## Updating Your Site

To update your site, simply commit and push changes to your GitHub repository:

```bash
git add .
git commit -m "New feature or fix"
git push origin main
```

Cloudflare Pages will automatically detect the push and trigger a new deployment.
