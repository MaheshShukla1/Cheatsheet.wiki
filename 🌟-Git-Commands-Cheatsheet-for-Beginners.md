> 📌 Learn Git step-by-step with practical examples  
> 🖤 Perfect for coding projects & GitHub uploads

---

## 🛠 1. Setup & Config
These commands are used **only once** when you start using Git.

| Command | Purpose | Example |
|---------|---------|---------|
| `git config --global user.name "Your Name"` | Set your Git username (used in commits) | `git config --global user.name "Aisha Khan"` |
| `git config --global user.email "you@example.com"` | Set your Git email | `git config --global user.email "aisha@example.com"` |
| `git config --list` | View your current Git settings | `git config --list` |

---

## 📂 2. Starting a Git Repository
Two main ways to start tracking your project with Git.

| Command | Purpose | Example |
|---------|---------|---------|
| `git init` | Create a **new** Git repository in current folder | `git init` |
| `git clone <url>` | Copy an **existing** repo from GitHub | `git clone https://github.com/user/project.git` |

---

## 📌 3. Tracking Files
Add files to be **tracked** and ready for committing.

| Command | Purpose | Example |
|---------|---------|---------|
| `git status` | Check changes in files | `git status` |
| `git add <file>` | Stage a single file for commit | `git add index.html` |
| `git add .` | Stage **all changes** in the folder | `git add .` |

---

## 💾 4. Committing Changes
Save your work into Git history.

| Command | Purpose | Example |
|---------|---------|---------|
| `git commit -m "message"` | Save staged changes with a message | `git commit -m "Added homepage design"` |
| `git log` | View commit history | `git log` |

---

## 🔄 5. Branching
Branches help you work on features separately.

| Command | Purpose | Example |
|---------|---------|---------|
| `git branch` | List all branches | `git branch` |
| `git branch <name>` | Create a new branch | `git branch feature-login` |
| `git checkout <name>` | Switch to a branch | `git checkout feature-login` |
| `git checkout -b <name>` | Create & switch to a new branch | `git checkout -b feature-login` |

---

## 📤 6. Push to GitHub
Send local commits to **GitHub**.

| Command | Purpose | Example |
|---------|---------|---------|
| `git remote add origin <url>` | Link local repo to GitHub | `git remote add origin https://github.com/aisha/myproject.git` |
| `git push -u origin main` | Push main branch first time | `git push -u origin main` |
| `git push` | Push changes | `git push` |

---

## 📥 7. Pull & Update
Get latest changes from GitHub.

| Command | Purpose | Example |
|---------|---------|---------|
| `git pull` | Get updates from remote repo | `git pull` |
| `git fetch` | Check for updates without merging | `git fetch` |

---

## 🧹 8. Undo Mistakes
Fix mistakes & reset changes.

| Command | Purpose | Example |
|---------|---------|---------|
| `git restore <file>` | Undo changes in a file | `git restore index.html` |
| `git reset --soft HEAD~1` | Undo last commit but keep changes | `git reset --soft HEAD~1` |
| `git reset --hard HEAD~1` | Undo last commit **and** delete changes | `git reset --hard HEAD~1` |

---

## 🎯 Quick Practice Plan
1. **Initialize repo:** `git init`
2. **Create file:** `index.html`
3. **Stage changes:** `git add index.html`
4. **Commit changes:** `git commit -m "Fi
