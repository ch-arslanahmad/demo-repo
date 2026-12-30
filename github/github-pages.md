# GitHub Pages

## How to use GitHub Pages

GitHub Pages is a free service from GitHub for hosting static websites. It is often used to showcase portfolios, skills, and projects, or to host blogs and documentation. It works for sites that do not require a backend.

You can create one user or organization site per account, as well as unlimited project sites.

## Requirements

- A GitHub account
- Git (optional)

## Considerations

- GitHub Pages hosts static sites built with HTML, CSS, and JavaScript.
- The repository generally needs to be public to publish a site. Private repository publishing may be available on eligible paid plans. Do not store sensitive information in site files.
- Each user or organization can have one main site (for example, `username.github.io`) and unlimited project sites.

## Step-by-step guide

### Method 1: GitHub Web or Desktop

1. Create a repository on GitHub, either on the web or in GitHub Desktop.
   - **Web:** Click **New** on the dashboard, or click **+** in the top-right corner and select **New repository**.

     <img width="1294" height="648" alt="GitHub dashboard new repository menu" src="https://github.com/user-attachments/assets/7b7daafb-4f71-4962-87b7-bdfbe888f5bd" />

   - **Desktop:** Press `Ctrl+N`, or click **File** and then **New Repository**.
2. For a main user site, name the repository `username.github.io`, replacing `username` with your exact GitHub username. Make the repository public.
3. Initialize the repository with a `README.md`.
4. In GitHub Desktop, choose the local directory for the repository. The files in that folder will be added. Then click **Publish branch**.
5. If creating the repository on the web, upload your site files and commit them.
6. After publishing, visit `https://username.github.io/` to view the site. For example: <https://ch-arslanahmad.github.io/>.

### Method 2: Git CLI

1. Create a repository on GitHub.
2. Create a local folder for the repository and navigate to it in Git Bash:

   ```bash
   cd folder/subfolder
   ```
<img width="579" height="374" alt="git-bash-cd-commands" src="https://github.com/user-attachments/assets/38e7cb4e-c5cd-4704-809b-72da6879176e" />

3. Add your site files to the directory.
4. Run the following commands:

   ```bash
   git init
   git remote add origin https://github.com/username/username.github.io.git
   git add .
   git commit -m "Initial commit message"
   git push -u origin main
   ```

5. After publishing, visit `https://username.github.io/` to view the site. For example: <https://ch-arslanahmad.github.io/>.

### Method 3: Configure Pages for an existing repository

This method lets you use a repository with any name.

1. Open the repository and click **Settings**.

<img width="1365" height="654" alt="github-repo-settings-tab" src="https://github.com/user-attachments/assets/d5e1ed74-7ca7-410c-ab33-11a9760b9330" />


2. In the left sidebar, under **Code and automation**, click **Pages**.

<img width="1353" height="730" alt="github-pages-settings-sidebar" src="https://github.com/user-attachments/assets/908be630-2bc4-44a9-81af-c4f7b8fa020f" />

3. Under the build and deployment settings, choose the branch to publish from, usually `main`, and select the root folder if prompted.

<img width="1366" height="632" alt="github-pages-branch-select" src="https://github.com/user-attachments/assets/373df5c6-602a-47c2-a7d9-6a57d9a3e591" />   

5. Click **Save**.

<img width="822" height="126" alt="github-pages-save-main-branch" src="https://github.com/user-attachments/assets/17c1ef49-56b0-4d6f-884d-f7e75b78257b" />

6. After publishing, open the site URL shown in the Pages settings. A project site usually uses a URL like `https://username.github.io/repository-name/`.
