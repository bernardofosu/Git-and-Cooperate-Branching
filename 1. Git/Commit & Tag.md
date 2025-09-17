🧩 **Git Core Objects — Commit & Tag (Printable Note)**

---

## 🧱 Commit — **What it really is**

A **commit object** is a named, immutable record that captures **who** did **what** and **when**, and—most importantly—**which tree** (project state) it points to. Think of it as the **index card** that labels a snapshot.

* 🌳 **tree** → the root tree (the snapshot’s directory state)
* 👪 **parent(s)** → one for normal commits; two+ for merge commits
* 👤 **author** & **committer** → names, emails, timestamps (may differ)
* 📝 **message** → why this change exists
* 🔏 optional **gpgsig** → commit signature block (signed commits)

> A commit **does not store file bytes** itself; it **points** to a **tree** that points to **blobs/trees**.

---

### 🔑 Key points (Commit)

* 🧭 **Snapshot pointer**: commit → tree → (trees/blobs)
* 🔗 **History link**: parents connect commits into a chain/DAG
* ♻️ **Immutable by ID**: any change (tree, message, author, parent) → **new commit hash**
* 🕒 **author vs committer**: author wrote it; committer applied it (e.g., during a rebase)
* 🧾 **No diffs inside**: `git show` computes diffs **between snapshots**

---

### 💬 Q\&A (Commit)

* **Does a commit store files?** → No. It stores **metadata** and a **pointer to a tree**.
* **Why does `--amend` change the hash?** → Amending changes metadata/parents → **new commit ID**.
* **What’s a merge commit?** → A commit with **2+ parents**, joining histories.

---

### 🧪 Example — raw commit object

```bash
# Show the raw commit
git cat-file -p <commit_hash>
```

**Output sketch**

```
tree 1f2e3d...
parent a7b8c9...
parent 0a1b2c...          # only on merge commits
author Nana <nana@dev> 1694940000 +0000
committer Nana <nana@dev> 1694940300 +0000

Add login form validation
```

---

### 🧰 Handy commands (Commit)

```bash
# Commit metadata and diff
git show <commit>

# Tree (snapshot root) a commit points to
git cat-file -p <commit>   # look for the 'tree' line

# Pretty/raw formats
git show --no-patch --pretty=raw <commit>

git log --oneline --graph --decorate

# Who changed a line (time travel)
git blame path/to/file
```

---

### ⚠️ Gotchas (Commit)

* ✍️ `git commit --amend` rewrites history (new ID)
* 🔀 `rebase` rewrites commit IDs for moved/edited commits
* 🔏 Signed commits require **GPG/SSH key** setup (verify with `git verify-commit`)
* ⏱️ Clock skew can make author/committer times look odd

---

### 👶 Layman explainer (Commit)

A **commit** is the **label card** for a photo: it says **which photo (tree)**, **who took it**, **when**, and **why**—and which **previous photo(s)** it follows.

---

### 🧭 3 commits + 1 merge (Commit evolution)

```
feature: C1 ← C2
main:    A1 ← A2 ← A3
                 \   
                  \→  M   (merge commit, parents: A3 and C2)
```

* **M** points to a **new tree** that contains the merge result
* **M** has **two parents**: `A3` and `C2`

✅ **Takeaway**: Commits form a **DAG** by parent links; each commit’s **hash** depends on its metadata + parents + tree.

---

### 🧠 One‑liner (Commit)

**Commit = immutable record that points to a snapshot (tree) and links to parent commit(s), with who/when/why metadata.**

---

## 🏷️ Tag — **What it really is**

A **tag** gives a **human name** to an object (usually a commit). There are two kinds:

* 🪶 **Lightweight tag** → just a **ref**: `refs/tags/v1.0` → `<commit_hash>`
* 📝 **Annotated tag (tag object)** → a **real object** with:

  * `object <hash>` (usually a commit)
  * `type <type>` (commit/tree/blob/tag)
  * `tag <name>` (e.g., v1.0)
  * `tagger <name email date>`
  * **message** (release notes)
  * optional **PGP signature** block

> Annotated tags are best for **releases**: they can be signed, include notes, and preserve who/when info.

---

### 🔑 Key points (Tag)

* 🧭 **Lightweight** = simple name → hash (no object body)
* 🧾 **Annotated** = full object with message, tagger, optional signature
* 🔐 **Signed tags** (`-s`) can be verified with `git verify-tag`
* 🔗 Tags can point to **any object type** (commonly commits)

---

### 💬 Q\&A (Tag)

* **Which should I use for releases?** → **Annotated** tags (message, signer, date)
* **Do tags move?** → Conventionally **no**; you *can* retag, but avoid changing published tags
* **Why doesn’t my teammate see my tag?** → Tags aren’t fetched/pushed by default; use `--tags`

---

### 🧪 Example — raw annotated tag object

```bash
# Create annotated tag
git tag -a v1.0 -m "Release v1.0" <commit>

# Show raw tag object
git cat-file -p $(git rev-parse v1.0^{tag})
```

**Output sketch**

```
object a7b8c9...
type commit
tag v1.0
tagger Nana <nana@dev> 1694940400 +0000

Release v1.0
-----BEGIN PGP SIGNATURE-----
...
-----END PGP SIGNATURE-----
```

---

### 🧰 Handy commands (Tag)

```bash
# List tags (with notes)
git tag -l -n

# Create tags
git tag v1.0                 # lightweight
git tag -a v1.0 -m "notes"   # annotated

# Verify signed tag
git verify-tag v1.0

# Push/pull with tags
git push origin v1.0
git push --tags

git fetch --tags

# Describe nearest tag
git describe --tags --always
```

---

### ⚠️ Gotchas (Tag)

* ⛔ **Retagging** (moving a published tag) confuses consumers; avoid or coordinate
* 🔐 **Signature verification** requires shared keys/trust
* 🌐 **Tags not auto‑pushed/fetched** — remember `--tags` or specific tag names

---

### 👶 Layman explainer (Tag)

A **tag** is a **sticky note** you place on a specific commit. A **lightweight tag** is just the sticky note’s label; an **annotated tag** also has a **note on the back** (message, who/when, signature).

---

### 🧭 Example timeline with tags

```
C1 ← C2 ← C3 ← C4
         ↑
       v1.0        (lightweight or annotated)
```

* The tag **name** (`v1.0`) resolves to the **same commit** for everyone
* Release notes/signature live **inside** an **annotated tag object**

---

### 🧠 One‑liner (Tag)

**Tag = a human‑named pointer to an object; annotated tags are first‑class objects with message/signer, perfect for releases.**
