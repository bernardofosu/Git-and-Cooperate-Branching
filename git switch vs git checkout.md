🔀 Difference: git switch vs git checkout

Both can move you to another branch, but switch is the newer, simpler command (added in Git 2.23) — part of Git’s effort to make commands less confusing.

git checkout

Multipurpose command (does 3 things):

Switch branches

git checkout develop


Create + switch

git checkout -b feature/login


Restore files

git checkout README.md


⚠️ Because it does too many things, it confuses new users.

git switch

Dedicated to branch switching only.

Easier and safer syntax.

Examples:

# Switch to an existing branch
git switch develop

# Create and switch to a new branch
git switch -c feature/login


❌ git switch does not restore files — it’s only about branches.

✅ TL;DR

origin/HEAD = symbolic ref → default branch of remote.

origin/main = actual remote-tracking branch.

git checkout = old, multipurpose (branch switch + file restore).

git switch = newer, safer, branch-only alternative.