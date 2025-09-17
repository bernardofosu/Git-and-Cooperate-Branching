🐙 **GitHub → GitHub CLI (`gh`)**

* 🧰 **What it is:** GitHub from the terminal (PRs, issues, releases, Actions, etc.)
* 🔐 **Login:**

  ```bash
  gh auth login            # interactive (web or token)
  # or: read token from stdin
  gh auth login --with-token
  ```
* 🧪 **Common examples:**

  ```bash
  gh repo clone owner/repo
  gh pr create
  gh pr status
  gh issue list
  gh release create
  ```
* 📄 **Docs / quickstart:** GitHub Docs

---

🦊 **GitLab → GitLab CLI (`glab`)**

* 🧰 **What it is:** GitLab features from the terminal (MRs, issues, pipelines, etc.)
* 🔐 **Login (usually with a Personal Access Token):**

  ```bash
  glab auth login   # choose gitlab.com or self-hosted → Web or Token
  ```

  *Typical PAT scopes:* `api`, `write_repository`.
* 🧪 **Common examples:**

  ```bash
  glab mr create
  glab issue list
  glab pipeline ci status
  glab repo clone
  ```

> 📝 **Notes:** These tools **complement `git`**, not replace it. Keep using `git commit/push/pull` for Git; use `gh`/`glab` for host features (PR/MR, issues, releases, pipelines). Both support web or token auth; tokens are easy to **scope**, **revoke**, and **rotate** (safer than passwords).

---

📡 **Remote vs Local history (what you’re actually seeing)**

* 🏠 **Local branch history:**

  ```bash
  git log main
  ```
* 🌍 **Remote-tracking history (as of last fetch):**

  ```bash
  git log origin/main
  # refresh first:
  git fetch
  ```
* 🔍 **What remote has that you don’t (need to pull):**

  ```bash
  git log --oneline --graph --decorate main..origin/main
  ```
* 📤 **What you have that remote doesn’t (would push):**

  ```bash
  git log --oneline --graph --decorate origin/main..main
  ```
* 🧾 **Peek remote refs without fetching:**

  ```bash
  git ls-remote origin --heads --tags
  ```

---

🪟 **Installing GitHub CLI on Windows**

* ✅ **Winget (easiest):**

  ```powershell
  winget install --id GitHub.cli -e
  # reopen PowerShell
  gh --version
  gh auth login
  ```
* 🍫 **Chocolatey:**

  ```powershell
  choco install gh -y
  ```
* 📦 **MSI:** Download “GitHub CLI for Windows”, run installer, then open a new shell.

> 💡 **PAT reminder:** When creating a Personal Access Token, **copy it immediately** — you won’t see it again.

---

📁 **“fatal: not a git repository” — why?**

* You ran `git` **outside** a repo (no `.git/` folder).
* ✅ Fix:

  ```bash
  # go into an existing repo
  cd /mnt/c/Users/ofosu/Desktop/private-repo
  git status

  # or clone it first
  gh repo clone ofosubernard2/private-repo
  cd private-repo
  git status
  ```

---

🔑 **Auth & credentials (so you don’t paste tokens every time)**

* `gh auth login` authenticates **GitHub CLI** and can also configure **Git over HTTPS** to use your credentials.
* 🧰 Check your credential helper:

  ```bash
  git config --global credential.helper
  ```

  * ✅ On Windows, prefer **`manager-core`** (secure Windows Credential Manager):

    ```bash
    git config --global credential.helper manager-core
    ```
  * ⚠️ If you see **plain text** saved, you’re likely using `store` (writes to `~/.git-credentials`). Switch to a secure helper.
* 🔐 Alternative: **SSH keys** and use `git@github.com:owner/repo.git` (no token prompts).

---

🧠 **Mental model recap**

* Logging in with `gh`/`glab` **doesn’t sync repos** — it only **authenticates** you.
* **Remote changes** (e.g., files created on GitHub) appear locally **after** you:

  * `git fetch` → compare, then `git merge`/`git rebase`, or
  * `git pull` (fetch + integrate), or
  * `git clone` (fresh copy).
* For history, compare **`main`** (local) vs **`origin/main`** (remote-tracking).
