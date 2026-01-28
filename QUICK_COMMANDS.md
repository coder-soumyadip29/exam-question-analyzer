# ⚡ Quick Command Reference

## First Time Setup (One-time only)

```bash
# 1. Navigate to your project folder
cd /path/to/exam-question-analyzer

# 2. Initialize Git
git init

# 3. Add all files
git add .

# 4. First commit
git commit -m "Initial commit: Exam Question Pattern Analyzer"

# 5. Add GitHub remote (replace 'yourusername' with your GitHub username)
git remote add origin https://github.com/yourusername/exam-question-analyzer.git

# 6. Push to GitHub
git branch -M main
git push -u origin main
```

---

## Daily Workflow

```bash
# 1. Check what changed
git status

# 2. Add specific file
git add filename.html

# OR add all changed files
git add .

# 3. Commit with message
git commit -m "Add feature: year-wise comparison"

# 4. Push to GitHub
git push
```

---

## Useful Commands

```bash
# View commit history
git log --oneline

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Discard all changes
git reset --hard HEAD

# Pull latest from GitHub
git pull origin main

# Create new branch
git checkout -b new-feature

# Switch to main branch
git checkout main

# View all branches
git branch

# Delete a branch
git branch -d branch-name
```

---

## GitHub Pages Setup

```bash
# After initial push, enable GitHub Pages:
# 1. Go to repository Settings
# 2. Click Pages (sidebar)
# 3. Select 'main' branch
# 4. Save

# Your site: https://yourusername.github.io/exam-question-analyzer/exam_analyzer.html
```

---

## Quick Fixes

**Problem: Need to change last commit message**
```bash
git commit --amend -m "New commit message"
git push --force
```

**Problem: Forgot to add a file**
```bash
git add forgotten-file.html
git commit --amend --no-edit
git push --force
```

**Problem: Want to sync with GitHub**
```bash
git pull origin main
```

---

## Configure Git (First time on new computer)

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Check configuration
git config --list
```

---

## Clone Your Repository on Another Computer

```bash
git clone https://github.com/yourusername/exam-question-analyzer.git
cd exam-question-analyzer
```

---

**Pro Tip**: Save this file for quick reference! 📌
