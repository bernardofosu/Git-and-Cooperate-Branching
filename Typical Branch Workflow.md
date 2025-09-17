🏗 Typical Branch Workflow
1. Mainline Branches

main (or master) → production-ready, always stable.

develop → integration branch where features are merged before release.

2. Feature Branches

Developers create their own branches from develop (or sometimes main if no develop).

Naming convention:

feature/login

feature/logout

feature/dashboard

Example workflow:

# Start from develop
git checkout develop
git pull origin develop

# Create new branch for login work
git checkout -b feature/login

3. Developer Sub-Branches (optional)

If multiple devs work on the same feature (login), they can branch under it:

feature/login/ui

feature/login/backend

These look “nested” but are just branch names.

4. Merging Back

When finished, devs push their branch and open a Pull Request (PR) or Merge Request (MR).

The feature branch (e.g., feature/login) gets merged back into develop.

Squash or rebase may be used to clean history.

5. Release Flow

From develop, you may create release/1.0.

Fix bugs in release branches.

Merge release/1.0 into main for production.

✅ So yes:
If you set up a repo with a convention like feature/, devs will create branches under it (feature/login, feature/logout, etc.).

This makes it clear what each branch is for, keeps history tidy, and lets you manage PRs cleanly.