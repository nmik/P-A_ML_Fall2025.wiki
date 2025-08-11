# 🧭 Getting Started

## 💡1. Create a GitHub Account

If you don’t have a GitHub account yet, follow these steps:

* Go to https://github.com/join
* Choose a username (this will be your GitHub nickname)
* Enter your email address and create a password
* Follow the prompts to verify your email and set up your account

## 🔁 2. Fork the Repository

* Visit the course repository: [https://github.com/nmik/P-A_ML_Fall2025](This ruleset does not target any resources and will not be applied.)
* Click the Fork button (top-right corner)
* This will create your own copy of the repository under your account

## 🌿 3. Create Your Working Branch

In your fork:
    git clone https://github.com/<yourusername>/P-A_ML_Fall2025.git
    cd P-A_ML_Fall2025
    git checkout -b <yourname>_branch

Replace <yourusername> and <yourname> accordingly.
You can now work freely in this branch.

## 💾 4. Save Your Work

If you create or modify files you'd like to keep:

    git add -p        # Interactively select changes to stage (":q" to exit)
    git status        # Double-check what’s staged

    git add <file_name_to_save>
    git commit -m "Your message"
    git push origin <yourname>_branch

## 5. Keep Your Fork in Sync with the Main Repository

* 🔄 Sync from nmik/P-A_ML_Fall2025
> On your fork’s GitHub page:
> Click Sync fork → Update branch (this merges in upstream changes to your fork’s main)

* 🔁 Rebase Your Branch
> In your terminal:
    git checkout main          
    git pull origin main         # Make sure your local main is up to date

    git checkout <yourname>_branch
    git rebase main

> 💡 **Tip:** Before rebasing, it's good practice to:
> - Run `git add -p` to stage selected changes  
> - Check `git status` to see the current state  
> - Make sure you’ve committed any work you want to keep


