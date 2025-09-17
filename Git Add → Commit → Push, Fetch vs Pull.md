🚀 **Git Add → Commit → Push, Fetch vs Pull — Quick Guide**

---

## 🧱 1) Stage & Commit (local)

**See what changed**

```bash
git status
```

* 🔴 *Untracked* = Git doesn’t know the file yet (e.g., `1.txt`).

**Track + stage**

```bash
git add .          # or: git add 1.txt
```

* 🟢 *Changes to be committed* = staged.

**Commit to the local repo**

```bash
git commit -m "Added 1.txt"
```

* 🧾 Good messages: short, imperative (e.g., "Create 2.txt").

**Undo helpers**

```bash
git restore --staged <file>   # unstage
# or
git rm --cached <file>        # untrack but keep file
```

---

## 🌐 2) Connect a remote & push

**Add or check the remote**

```bash
git remote add origin https://github.com/OWNER/REPO.git
# verify
git remote -v
```

**First push (set upstream)**

```bash
git push -u origin main
```

* 📎 `-u` saves the upstream so later you can just `git push`.

**Next pushes**

```bash
git push
```

---

## ⬇️ 3) Fetch vs Pull

**git fetch** = *download updates* from the remote **without** touching your working files.

```bash
git fetch origin
```

* Updates remote‑tracking refs like `origin/main` and writes `.git/FETCH_HEAD`.
* Your current branch and files **do not change**.

**git pull** = **fetch + integrate** (merge *or* rebase) into your current branch.

```bash
git pull            # default: fetch + merge
# or prefer rebase
git config pull.rebase true
git pull            # fetch + rebase
```

* 🧩 Use `pull --rebase` to keep linear history.

**Integrate manually after fetch**

```bash
git merge origin/main   # or: git rebase origin/main
```

---

## 🕵️ 4) Read the log like a pro

**Pretty log**

```bash
git log --oneline --graph --decorate --all
```

* `HEAD -> main` = your current branch tip.
* `(origin/main, origin/HEAD)` = the *remote‑tracking* tip.
* *Merge commit* messages look like: `Merge branch 'main' of https://github.com/...`.

**Show details of last commits**

```bash
git log
```

---

## 🧭 5) Typical workflow

1. Edit files ✍️
2. `git add .` ➜ stage ✅
3. `git commit -m "Message"` ➜ snapshot 📸
4. `git pull --rebase` ➜ sync before pushing 🔄
5. Fix conflicts if any ⚔️
6. `git push` ➜ publish 🚀

---

## 🛟 6) Quick recovery

```bash
git reflog                 # find previous positions
git reset --hard HEAD@{1}  # jump back one move
```

---

## 🧰 Cheat sheet

```bash
git status                        # what changed
git add <file> | .                 # stage
git commit -m "msg"                # commit

git remote -v                      # show remotes
git push -u origin main            # first push

git fetch                          # update refs only
git pull --rebase                  # fetch + rebase into branch

git log --oneline --graph --decorate --all  # visual history
```

---

### ✅ Key takeaways

* **Add** puts changes in the **index**, **commit** saves a **snapshot** locally.
* **Fetch** updates **remote info** only; **pull** updates your **branch + files**.
* Set upstream once with `-u`, then `git push` is simple.
* Read logs with `--graph --decorate` to see `HEAD -> main` vs `origin/main` clearly.

---

## 👶 Layman understanding — Fetch, Pull & Rebase

### 📨 `git fetch` (just check the mailbox)

* **What it does:** downloads new commits from the server and updates your local *remote‑tracking* pointers (e.g., `origin/main`).
* **What it doesn’t do:** it **does not** change your files or your current branch.
* **Why use it:** to *see what changed* before you mix it into your work.
* **Try it:**

  ```bash
  git fetch origin
  git log --oneline --graph --decorate --all   # you'll see origin/main move
  ```

### 🔄 `git pull` (fetch + integrate now)

* **What it does:** runs `fetch`, then **integrates** the remote changes into your current branch.
* **Default integration:** a **merge**, which may create a merge commit.
* **Popular alternative:** `git pull --rebase` to keep a **clean, linear history**.
* **Use when:** you’re ready to update your branch and keep going.

### ✍️ `git rebase` (re‑write your local commits on top)

* **What it does:** takes *your local commits* and **replays** them on top of the latest base (e.g., `origin/main`).
* **Why:** keeps history straight (no merge bubbles). Your code stays the same, but the **commit IDs change**.
* **Rule:** **Don’t rebase commits you’ve already pushed** to shared branches (you’ll rewrite teammates’ history).
* **Common flow:**

  ```bash
  git fetch origin
  git rebase origin/main   # put your local commits on top of remote main
  # fix conflicts →
  git add <files>
  git rebase --continue    # or --abort to stop
  ```

### 🧠 Visual cheat

```
Before:
A---B (origin/main)
     \
      C---D (main)

Pull (merge):
A---B-----M (main)
     \   /
      C---D

Rebase:
A---B---C'---D' (main)
```

* **Merge** makes a new **M** commit tying both lines together.
* **Rebase** **replays** `C,D` on top, creating new commits `C',D'` (new hashes), so your push is usually a fast‑forward.

### ✅ When to use what

* **Fetch**: you want to inspect changes first; low risk, no working‑tree changes.
* **Pull (merge)**: quick update; okay if merge commits are fine for your team.
* **Pull (rebase)**: prefer **linear history** while staying simple.
* **Rebase (manual)**: you need full control or want to edit/squash your local commits before pushing.

### ⚠️ Gotchas

* Rebase **rewrites** commits; avoid rebasing shared/pushed history.
* During rebase conflicts, resolve, `git add`, then `git rebase --continue` (or `--abort`).
* Configure once to prefer rebase on pulls:

  ```bash
  git config --global pull.rebase true
  ```
