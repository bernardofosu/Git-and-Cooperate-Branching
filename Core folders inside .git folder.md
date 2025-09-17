🗂️ **Inside `.git/` — What Every Folder & File Does**

> A quick, practical map of the items you’ll see inside a Git repository’s **`.git/`** directory. Items shown below match what you have in your screenshot, plus a short “extras” section for files that appear during specific operations.

---

## 📁 Core folders

### 1) **objects/**

* 💾 Git’s **object database** (content‑addressable): stores **blobs**, **trees**, **commits**, **tag objects**.
* 📦 Layout:

  * `objects/aa/…` → **loose objects** (zlib‑compressed)
  * `objects/pack/pack-*.pack` + `.idx` → **packfiles** (many objects + deltas)
  * `objects/info/` → auxiliary indices/info
* 🔧 Useful:

  * `git count-objects -vH`, `git gc`, `git verify-pack`.

### 2) **refs/**

* 🏷️ **References** (pointers) to object IDs.

  * `refs/heads/` → local **branches** (e.g., `refs/heads/main`)
  * `refs/tags/`  → **tags**
  * `refs/remotes/` → **remote‑tracking** branches (e.g., `origin/main`)
* 🧠 Related file: **`packed-refs`** (appears when refs are packed into a single file).

### 3) **logs/**

* ⏪ **Reflogs**: history of where refs have pointed.

  * `logs/HEAD` and `logs/refs/...`
* 🛟 Recovery with `git reflog`, `HEAD@{n}`, `branch@{time}`.

### 4) **hooks/**

* 🪝 Client‑side **hook scripts** (e.g., `pre-commit`, `commit-msg`, `pre-push`).
* 🧪 Usually sample files (`*.sample`) until you add your own.
* 🔐 Great for linting, signing, policy checks.

### 5) **info/**

* 🧾 Misc repo metadata.

  * `info/exclude` → a local, repo‑specific **ignore** (like a private `.gitignore`).
  * May also contain advanced knobs (e.g., **alternates**) in special setups.

---

## 📄 Core files (top level)

### **HEAD**

* 🎯 Your **current position**.
* Usually a **symbolic ref** containing `ref: refs/heads/<branch>`.
* In **detached HEAD**, it contains a raw commit hash.

### **config**

* ⚙️ Repo‑local **configuration** (`[core]`, `user.*`, remotes, etc.).
* Complements global (`~/.gitconfig`) and system configs.

### **index**

* 🧱 The **staging area** (binary file).
* Lists paths, modes, blob IDs, and conflict stages.
* Inspect with `git ls-files -s`.

### **COMMIT\_EDITMSG**

* 📝 The **message** from your most recent commit edit.
* Used as a draft/template when commits are amended.

### **ORIG\_HEAD**

* 🛑 Safety pointer: the **previous HEAD** before operations like **merge**, **rebase**, **reset**.
* Handy for undo: `git reset --hard ORIG_HEAD`.

### **FETCH\_HEAD**

* 🌐 Records what was **fetched** from remotes (refs + hashes).
* Used by merge/fast‑forward decisions after `git fetch`.

### **description**

* 🏷️ Short repo description (used by tools like **gitweb**). Often unused locally.

---

## 🧩 Common extras you may also see

* **`packed-refs`** → condensed refs file (instead of separate files under `refs/`).
* **`MERGE_HEAD`**, **`MERGE_MSG`** → present during an in‑progress **merge**.
* **`CHERRY_PICK_HEAD`**, **`REVERT_HEAD`** → during cherry‑pick or revert.
* **`SQUASH_MSG`** → message template during squash merges.
* **`gc.log`** → last garbage‑collection log.
* **`shallow`**, **`objects/pack/…promisor`** → shallow/partial clone markers.
* **`rebase-apply/`**, **`rebase-merge/`** → during interactive/non‑interactive **rebase**.
* **`worktrees/`** → exists when using multiple linked worktrees.

---

## ✅ Quick inspection commands

```bash
# Where am I? (symbolic)
cat .git/HEAD

# What commit does my branch/tags point to?
git show-ref --heads --tags

# What did the last fetch bring in?
cat .git/FETCH_HEAD

# Peek at the index (staging area)
git ls-files -s | head

# Recent ref movements (reflog)
git reflog --date=local | head
```

---

## 🧠 One‑liner

**`.git/`** is your repo’s **brain & history**: objects store content, refs name snapshots, logs remember pointer moves, the index stages changes, and config/HEAD glue it all together.
