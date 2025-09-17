🧭 **Git Pointers & Recovery — Reflog (Printable Note)**

---

## 🧱 What the reflog really is

The **reflog** is Git’s *local* diary of where your references (like **HEAD**, **branches**, **tags**, **remote‑tracking** refs) have pointed **over time**. It lets you **time‑travel** to previous states and **recover** from mistakes (e.g., hard resets, rebases, branch deletions).

* 🧭 **HEAD reflog** records where your checkout pointer moved
* 🌿 **Branch reflogs** record movements of branch tips (e.g., `main`)
* 🌐 **Remote‑tracking reflogs** record updates to `origin/main` after fetch/pull
* 🗄️ Stored under `.git/logs/HEAD` and `.git/logs/refs/...`

> Reflogs are **local only** (not pushed/pulled). A fresh clone starts with **empty** reflogs.

---

### 🔑 Key points

* 🕰️ **Every ref move is recorded**: commits, merges, rebases, resets, checkouts, pulls/fetches
* 🔎 **Address past positions** with `HEAD@{n}` or `main@{yesterday}` time syntax
* 🛟 **Primary recovery tool** when you "lose" commits by reset/rebase/amend
* ⏳ **Expiry**: old entries are pruned over time (defaults often \~90 days reachable / \~30 days unreachable)
* 🔐 **Local safety net**: works even if commits are no longer referenced by branches/tags

---

## 💬 Q\&A

* **Does reflog travel with pushes/pulls?** → **No.** Only your local repo keeps your reflog.
* **What if I delete a branch?** → Its reflog may still exist; use it to recreate the branch at the old tip.
* **I did `reset --hard` and lost work—gone?** → Not if the commit is in the reflog; reset back to that entry.
* **After `rebase`, where is the old chain?** → In the reflog (`HEAD@{n}` or `ORIG_HEAD`).

---

## 🧪 Everyday recovery recipes

### 1) 😬 Undo a mistaken hard reset

```bash
# See recent HEAD movements
git reflog
# Pick the entry *before* the bad reset, e.g., HEAD@{2}
git reset --hard HEAD@{2}
```

### 2) 🔀 Recover pre‑rebase state

```bash
git reflog         # find the entry right before rebase started
# or use ORIG_HEAD (often set by rebase/merge)
git reset --hard ORIG_HEAD
```

### 3) 🌿 Restore a deleted branch

```bash
# Show the (now-deleted) branch's reflog
git reflog show my-feature
# Recreate at an old tip hash H
git branch my-feature H
```

### 4) 🕵️ Find a lost commit by message

```bash
git log -g --grep "WIP login" --oneline   # -g = walk reflog history
```

### 5) ⏱️ Time-based jump (human times)

```bash
git show HEAD@{yesterday}
# or
git reset --hard main@{2025-09-10 14:30}
```

---

## 🧰 Handy commands

```bash
# List movements for HEAD / a branch / a remote-tracking ref
git reflog                # same as: git reflog show HEAD
git reflog show main
git reflog show origin/main

# Walk reflog with git log (shows commits in reflog order)
git log -g --oneline --decorate

# Inspect a specific past position
git show HEAD@{3}

# Move branch back to a prior position (dangerous if published)
git reset --hard HEAD@{3}

# Expire/prune reflog entries (tune retention)
git reflog expire --expire=180.days --expire-unreachable=30.days --all

git gc   # will also clean up unreachable objects after expiry
```

---

## ⚠️ Gotchas & safety

* 🧯 **Act before expiry**: Once entries expire *and* objects become unreachable + pruned, recovery may be impossible.
* 🧷 **Detached HEAD**: You can create commits, but unless a ref points to them, they’re easy to lose after expiry—use `git branch` to anchor them.
* 🔁 **Force‑push vs reflog**: Your local reflog won’t know teammates’ force‑pushes; fetch and inspect `origin/main` reflog locally.
* 🪝 **Not global truth**: Reflogs differ per machine; coordinate when recovering team history.
* 🧪 **Shallow/partial clones**: may fetch on demand; reflogs only record what you actually gained/moved locally.

---

## 👶 Layman explainer — Reflog made simple

Think of the reflog as your **browser history** for Git pointers:

* Every time you **navigate** (checkout, commit, reset, rebase), a new history entry is added.
* You can jump back to an earlier page with **`HEAD@{n}`** or by **timestamp**.
* Even if a page (commit) has no visible bookmark (branch/tag), it’s still in history for a while.

---

## 🧭 Mini timeline — how refs move (and reflog records it)

```
# You start on main at C1
HEAD -> main -> C1
# Commit C2
HEAD -> main -> C2          (reflog: ... C1 -> C2)
# Reset to C1
git reset --hard C1
HEAD -> main -> C1          (reflog: ... C2 -> C1)
# Oops! restore C2 via reflog
git reset --hard HEAD@{1}   (the entry pointing at C2)
```

✅ **Takeaway**: The reflog remembers pointer jumps so you can **undo** them.

---

## ⏳ Defaults & config (typical)

* Retention (often): `gc.reflogExpire=90.days`, `gc.reflogExpireUnreachable=30.days`
* Enable/disable logging all refs: `core.logAllRefUpdates` (usually **on** for non‑bare repos)

> Exact defaults can vary by Git version/distribution; adjust per your needs.

---

## 🧠 One‑liner

**Reflog = your local time machine for refs — use `HEAD@{n}` / `branch@{time}` to jump back and recover lost work before it expires.**
