# GitHub Student Guide

## 1. What is GitHub?

**GitHub** is an online platform where you can store, manage, share, and collaborate on code and project files. It uses **Git**, a version-control system that helps track changes over time.

- **Repository (repo):** A project folder stored on GitHub.
- **Commit:** A saved snapshot of changes, with a message describing what changed.
- **README:** A project introduction or guide, usually displayed on the repository's main page.
- **Branch:** A separate line of work where changes can be made without directly changing the main version.
- **Clone:** A copy of a GitHub repository downloaded to your computer.
- **Push:** Send local changes to GitHub.
- **Pull:** Retrieve changes from GitHub.

## 2. Create Your GitHub Account

1. Open https://github.com/ in your browser.
2. Click **Sign up**.
3. Enter your email address, create a password, and choose a username.
4. Complete the verification steps.
5. Verify your email address.
6. Sign in to GitHub.

**Student tip:** Choose a professional username that you can use for your portfolio.

## 3. Create Your First Repository

1. Sign in to GitHub.
2. Click the **+** icon near the top-right corner.
3. Select **New repository**.
4. Enter a repository name, for example `my-first-web-project`.
5. Add a short description (optional).
6. Choose **Public** if you want people to view your project, or **Private** if you want to restrict access.
7. Select **Add a README file**.
8. Click **Create repository**.

Your repository is now created.

## 4. Upload Project Files (Without Git Commands)

You can upload files directly through your browser.

1. Open your repository.
2. Click **Add file**.
3. Select **Upload files**.
4. Drag and drop files or click **choose your files**.
5. Review the files you selected.
6. In the commit-message box, enter a message such as `Upload first project files`.
7. Click **Commit changes**.

You can upload HTML, CSS, JavaScript, images, documents, and other project files. Avoid uploading passwords, API keys, private information, or unnecessarily large files.

## 5. Edit a File on GitHub

1. Open your repository and click the file you want to edit.
2. Click the pencil icon (Edit this file), if available.
3. Make your changes.
4. Scroll down to the commit section.
5. Write a clear commit message, such as `Update homepage heading`.
6. Click **Commit changes**.

## 6. Write a Good README.md

A README helps visitors understand your project. You can create or edit `README.md` and include:

- Project name
- Project purpose
- Features
- Technologies used (HTML, CSS, JavaScript, etc.)
- How to open or use the project
- Screenshots (optional)
- Author name or contact (optional; do not share private information)

### Sample README

```markdown
# My First Web Project

## About
This is my first website project created during my web development course.

## Features
- Responsive layout
- Navigation menu
- Contact section

## Technologies
- HTML
- CSS
- JavaScript

## How to Run
Download or clone this repository and open `index.html` in a browser.
```

## 7. Publish a Website Using GitHub Pages

GitHub Pages can host many static websites (HTML, CSS, and JavaScript).

1. Open your website repository.
2. Click **Settings**.
3. Find **Pages** in the repository's settings menu.
4. Under the build/deployment source, select **Deploy from a branch** (if offered).
5. Choose the `main` branch and the `/ (root)` folder.
6. Click **Save**.
7. Wait for the deployment to finish. Revisit the Pages section to find your website link.

**Important:** GitHub Pages is for static sites. It does not directly run server-side applications such as PHP or a database-backed MySQL application.

## 8. Download or Clone a Repository

### Download ZIP

1. Open the repository.
2. Click **Code**.
3. Select **Download ZIP**.
4. Extract the ZIP file on your computer.

### Clone using Git (optional)

If Git is installed on your computer:

1. Open the repository.
2. Click **Code** and copy the HTTPS URL.
3. Open Terminal, Command Prompt, or Git Bash in the folder where you want the project.
4. Run:

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

Replace `USERNAME` and `REPOSITORY` with the actual account and repository names.

## 9. Basic Git Commands (Optional)

Run these commands in your project folder after installing Git:

```bash
git status
git add .
git commit -m "Describe my changes"
git push
```

| Command | Purpose |
|---|---|
| `git status` | Shows the status of your changes. |
| `git add .` | Stages changes in the current folder. |
| `git commit -m "message"` | Saves staged changes with a message. |
| `git push` | Uploads committed changes to a remote repository. |
| `git pull` | Retrieves and integrates remote changes. |

You may need to configure Git or authenticate with GitHub before using these commands.

## 10. Good Commit Messages

Use short, meaningful messages that describe what you did.

**Good examples:**
- `Add homepage layout`
- `Fix navigation links`
- `Update project README`
- `Add contact form styling`

**Avoid:**
- `asdf`
- `changes`
- `new`
- `final final`

## 11. GitHub Safety and Best Practices

- Never upload passwords, API keys, tokens, or private credentials.
- Do not upload sensitive personal information.
- Check files before making a repository public.
- Use clear repository names.
- Keep your README updated.
- Save your work regularly with commits.
- Use a separate branch for larger changes or experiments.
- Respect licenses and credit resources when required.

## 12. Student Practice Task

### Task: Publish Your Portfolio Project

Create a repository named `student-portfolio` and complete the following:

1. Create a GitHub account (if you do not already have one).
2. Create a public repository named `student-portfolio`.
3. Upload your portfolio website files (HTML, CSS, JavaScript, and images).
4. Create a `README.md` containing the project name, purpose, technologies, and features.
5. Make at least **three commits**, each with a meaningful message.
6. Publish the project using GitHub Pages.
7. Copy your repository link and live website link.
8. Submit both links to your instructor.

### Submission Checklist

- [ ] GitHub account created
- [ ] Repository created
- [ ] Project files uploaded
- [ ] README added
- [ ] Three meaningful commits completed
- [ ] GitHub Pages website published
- [ ] Repository link submitted
- [ ] Live website link submitted

---

**Learning outcome:** By completing this guide, students should be able to create a GitHub account, create and manage a repository, upload project files, document a project, track changes, and publish a basic website using GitHub Pages.
