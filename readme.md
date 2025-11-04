# 🌿 Git Branching — Complete Guide

This README helps you understand Git branching — from creation to merging and deletion — with clear examples, commands, and real folder names.  
By the end, you’ll be confident in creating and managing multiple branches in a project.

---

## 🧩 Example Project Structure

my-project/
│
├── index.html
├── style.css
└── scripts/
└── app.js

---

## ⚙️ Step 1: Initialize Your Repository

| Command                                          | Description                                 |
| ------------------------------------------------ | ------------------------------------------- |
| `git init`                                       | Initialize a new Git repository.            |
| `git add .`                                      | Stage all files for commit.                 |
| `git commit -m "Initial commit with base files"` | Commit the initial version of your project. |

✅ **Result:** A repository with the main branch (`main`).

---

## 🌱 Step 2: Create and Work with Feature Branches

Let’s create **three branches** for three separate tasks:

- `feature/login-page` → adds login page
- `feature/dashboard` → adds dashboard
- `bugfix/navbar` → fixes navigation bar issue

| Command                         | Description                                 |
| ------------------------------- | ------------------------------------------- |
| `git branch feature/login-page` | Create a branch for the login page feature. |
| `git branch feature/dashboard`  | Create a branch for the dashboard feature.  |
| `git branch bugfix/navbar`      | Create a branch for fixing the navbar.      |
| `git branch`                    | List all available branches.                |

✅ **Tip:** The `*` indicates your current active branch.

---

## 🚀 Step 3: Switch Between Branches

| Command                           | Description                      |
| --------------------------------- | -------------------------------- |
| `git checkout feature/login-page` | Switch to the login page branch. |
| `git checkout feature/dashboard`  | Switch to the dashboard branch.  |
| `git checkout main`               | Switch back to the main branch.  |

---

## 🧠 Step 4: Make Changes Inside Each Branch

### 🧩 In `feature/login-page`:

Create a new folder and files:

Login/
├── login.html
└── login.js

| Command                                      | Description            |
| -------------------------------------------- | ---------------------- |
| `git add login/`                             | Stage the login files. |
| `git commit -m "Added login page structure"` | Commit your changes.   |

---

### 🧩 In `feature/dashboard`:

Create files for the dashboard:

dashboard/
├── dashboard.html
└── dashboard.css

| Command                                  | Description                 |
| ---------------------------------------- | --------------------------- |
| `git add dashboard/`                     | Stage the dashboard folder. |
| `git commit -m "Added dashboard layout"` | Commit your dashboard work. |

---

### 🧩 In `bugfix/navbar`:

Fix the navigation bar inside `index.html`.

| Command                                        | Description           |
| ---------------------------------------------- | --------------------- |
| `git add index.html`                           | Stage the fixed file. |
| `git commit -m "Fixed navbar alignment issue"` | Commit your bug fix.  |

---

## 🔄 Step 5: Merge Branches into Main

When features are tested and ready, merge them into `main`.

| Command                        | Description                             |
| ------------------------------ | --------------------------------------- |
| `git checkout main`            | Move to the main branch before merging. |
| `git merge feature/login-page` | Merge the login page into main.         |
| `git merge feature/dashboard`  | Merge the dashboard into main.          |
| `git merge bugfix/navbar`      | Merge the navbar fix into main.         |

✅ **Result:** All features and fixes are now combined in `main`.

---

## ⚠️ Step 6: Handle Merge Conflicts

If two branches modified the same line in a file, Git will mark conflicts:

| Command                                               | Description                                      |
| ----------------------------------------------------- | ------------------------------------------------ |
| _(Manual)_ Edit the file to keep the correct version. |
| `git add <filename>`                                  | Stage the fixed file.                            |
| `git commit`                                          | Finalize the merge after resolving the conflict. |

---

## 🧹 Step 7: Delete Merged Branches

Once merged, you can safely delete them to keep the repository clean.

| Command                            | Description                          |
| ---------------------------------- | ------------------------------------ |
| `git branch -d feature/login-page` | Delete the merged login page branch. |
| `git branch -d feature/dashboard`  | Delete the merged dashboard branch.  |
| `git branch -d bugfix/navbar`      | Delete the merged bug fix branch.    |
| `git branch -D <branch>`           | Force delete if not yet merged.      |

---

## 🌍 Step 8: Push and Manage Remote Branches (GitHub, GitLab, etc.)

| Command                                       | Description                                        |
| --------------------------------------------- | -------------------------------------------------- |
| `git remote add origin <repo-url>`            | Connect your local repo to a remote one.           |
| `git push origin main`                        | Push your main branch to the remote repository.    |
| `git push origin feature/login-page`          | Push your feature branch to the remote repository. |
| `git push origin feature/dashboard`           | Push another feature branch.                       |
| `git push origin --delete feature/login-page` | Delete the feature branch from the remote.         |

---

## 🧭 Summary of All Commands

| Step | Command                             | Purpose               |
| ---- | ----------------------------------- | --------------------- |
| 1️⃣   | `git init`                          | Initialize repository |
| 2️⃣   | `git branch feature/login-page`     | Create new branch     |
| 3️⃣   | `git checkout feature/login-page`   | Switch branch         |
| 4️⃣   | `git add .` + `git commit -m ""`    | Save changes          |
| 5️⃣   | `git checkout main`                 | Return to main        |
| 6️⃣   | `git merge feature/login-page`      | Merge into main       |
| 7️⃣   | `git branch -d feature/login-page`  | Delete branch         |
| 8️⃣   | `git push origin main`              | Push to remote        |
| 9️⃣   | `git push origin --delete <branch>` | Delete remote branch  |

---

## 💡 Naming Conventions

| Type              | Example               | Use Case                |
| ----------------- | --------------------- | ----------------------- |
| Feature Branch    | `feature/login-page`  | New feature development |
| Bug Fix Branch    | `bugfix/navbar`       | Fixing existing issues  |
| Hot Fix Branch    | `hotfix/server-error` | Urgent production fix   |
| Experiment Branch | `experiment/new-ui`   | Testing an idea         |

---

## 🧠 Pro Tips

- Always run `git pull origin main` before merging to avoid outdated code conflicts.
- Use `git status` frequently to track your current branch and changes.
- Commit often with clear messages — it helps when merging later.
- Avoid working directly on `main`; always use branches for new work.

---

## ✅ Final Folder Structure After All Merges

my-project/
│
├── index.html
├── style.css
├── scripts/
│ └── app.js
├── login/
│ ├── login.html
│ └── login.js
└── dashboard/
├── dashboard.html
└── dashboard.css

### 🎉 We’ve Mastered Git Branching!

You can now confidently:

- Create new branches
- Work independently
- Merge features
- Handle conflicts
- Clean up unused branches
- Sync with remote repositories
