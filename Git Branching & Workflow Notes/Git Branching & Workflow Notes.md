🌿 Git Branching & Workflow Notes
📝 Create a Branch
# Create new branch
git branch feature-xyz

# Switch to it
git checkout feature-xyz
# OR in one step
git checkout -b feature-xyz


🔎 Check branches

git branch        # local branches
git branch -r     # remote branches
git branch -a     # all branches

🔀 Merge Branch
git checkout main
git merge feature-xyz


Fast-forward merge: moves the pointer forward if no new commits on main.

Recursive merge: creates a merge commit if histories diverged.

📦 Squash Merge
git checkout main
git merge --squash feature-xyz
git commit -m "Squashed feature-xyz work"


✅ All commits combined into a single commit.

🔁 Rebase Branch
git checkout feature-xyz
git rebase main


Replays commits from feature-xyz on top of main.

Keeps history linear, but rewrites commit hashes.

⬇️ Pull & Push
git pull               # fetch + merge
git pull --rebase      # fetch + rebase (linear history)

git push               # push branch to remote
git push -u origin feature-xyz   # first push (sets upstream)

📦 Stash (Save Work in Progress)
git stash              # stash changes
git stash save "msg"   # stash with message
git stash list         # list stashes
git stash pop          # apply & remove latest stash
git stash apply 2      # apply stash index 2 (keep it in list)
git stash drop 2       # delete stash index 2

🧹 Pop vs Apply

pop = apply changes AND remove from stash list.

apply = apply changes BUT keep in stash list.

🌍 Common Workflows

Feature Development

Create branch → commit → push → merge/rebase into main.

Hotfix

Branch from main → fix → push → merge quickly.

Stash Workflow

Stash uncommitted changes → pull/rebase → apply/pop stash back.

✅ Cheat Sheet Summary

git branch -b name → create & switch.

git merge → combine history.

git merge --squash → combine into 1 commit.

git rebase → replay commits linearly.

git pull/push → sync with remote.

git stash → save uncommitted work.

git stash pop → restore & drop.