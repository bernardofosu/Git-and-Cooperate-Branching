## 6. 🔁 Rollback in Git (TL;DR)

### TL;DR

* 💾 Git already has every past **snapshot** (**commit → tree → blobs**).
* 🔙 To “roll back,” Git doesn’t recompute anything — it either:

  * 📍 **Moves a reference** (e.g., `main`) to an older commit (**reset**), or
  * ➕ **Makes a new commit** that undoes changes (**revert**).
* 🎯 You can go to **any** earlier commit, not only the immediate previous one.

### 🧩 How the pieces work together

* **Commit = snapshot** → points to a **tree** (folder state) → which points to **blobs** (file contents).
* **Branch ref** (e.g., `main`) just points to the **latest commit** in that line.
* **Rollback** = either **move the ref** to an older commit’s snapshot, or **apply inverse changes** as a new snapshot.

### ⚙️ What Git actually does (no, it doesn’t scan everything)

* 📖 Reads the **target commit’s tree** (the snapshot you want).
* 🔄 Updates your **working directory** and **index** to match it (**reset**),
* or 🧮 computes **inverse diffs** between snapshots (**revert**) and **commits that**.

---

### 6.1 ✅ Revert (adds a new commit that undoes changes)

**Use on shared branches** (history remains intact).

Undo the latest commit:

```bash
git revert HEAD
```

Undo multiple commits (from `C2` up to `HEAD`):

```bash
git revert C2..HEAD
```

**Result:** Creates a **new commit** whose snapshot matches the old state — **no history rewrite**.

**When to use:** You’ve already pushed; teammates depend on published history.

---

### 6.2 🧭 Reset (moves the branch pointer back)

**Use for local work** or branches **not yet pushed**.

Move `main` back to a specific commit **and update files**:

```bash
git reset --hard <commit-hash>
```

Now `main` points to that older commit; your working tree matches its **tree**.

Keep your files staged/working but move the pointer (**soft reset**):

```bash
git reset --soft <commit-hash>
```

Great for squashing/fixing before pushing.

**When to use:** You control the branch and can safely rewrite its history.

---

### 6.3 🎯 Can I roll back to *any* commit?

Yes. Target by **hash** or name (e.g., `HEAD~3`, `v1.0`, a branch at a given point). Git uses the stored **snapshot** — no guessing.

---

### 6.4 🧪 Quick, safe rollback flow (shared branch)

Inspect history:

```bash
git log --oneline --graph --decorate
```

See what changed:

```bash
git diff <old>..<new>
```

Revert what you need:

```bash
git revert <range-or-specific-commits>
```

Push:

```bash
git push
```

### 6.5 🏠 Quick, local rollback flow (unpublished work)

```bash
git log --oneline
git reset --hard <target-commit>
```

---

### 6.6 🧠 Mental model

* **Revert** = “add a **new snapshot** that looks like the old photo.”
* **Reset**  = “**move the branch’s bookmark** back to the old photo.”

```
# RESET (rewrite pointer)
main: C1 ← C2 ← C3
$ git reset --hard C1
main: C1           (C2, C3 no longer on main)

# REVERT (new commit that undoes)
main: C1 ← C2 ← C3
$ git revert C3
main: C1 ← C2 ← C3 ← C4   (C4 undoes C3)
```
