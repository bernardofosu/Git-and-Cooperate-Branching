🌳 **What a tree really is**

A Git **tree** is the object that represents a **folder (directory)** at a point in time.
It maps **names** to **object IDs** (blobs or other trees) and remembers **modes/permissions** — but **not** file contents.

* 🗂️ Tree = directory listing: *name → (mode, type, hash)*
* 🔗 Entries can point to **blobs** (files) or **trees** (subfolders)
* 🧭 Commit (snapshot) → **points to one root tree** that describes the whole project

---

### 🔑 Key points

* 🧱 **Holds structure, not bytes**: trees track **filenames/paths** and **modes**; **blobs** hold content
* 🧩 **Composable**: trees can contain other trees (nested folders)
* 🧮 **Content‑addressed**: a tree’s ID is a hash of its entries; change a name, mode, or target hash → **new tree ID**
* ♻️ **Reused when unchanged**: if a folder doesn’t change, its tree (ID) is **reused** across commits
* 🔐 **Minimal metadata**: no timestamps; stores *mode, type, object hash, name*

**Common modes**

* `100644` = normal file (blob)
* `100755` = executable file (blob)
* `120000` = symlink (blob with link text)
* `040000` = subtree (tree)
* `160000` = submodule gitlink (commit id of another repo)

---

### 💬 Q\&A: Tree vs Blob vs Commit

* **Is a tree a folder?**
  **Yes (logically)** — it lists names and where each name points.
* **Does a tree store file content?**
  **No** — content is in **blobs**.
* **Does a commit store files?**
  A **commit** points to a **root tree**; the tree hierarchy points to all file blobs.
* **Do trees know their parent commit?**
  **No** — commits point to trees (direction is one‑way).

---

### 🧪 Example — tiny repo and its tree

```
# Files in the working dir
README.md         ("Hello")
src/app.py        ("print('hi')\n")
```

**Root tree T1**

```
T1
├── README.md   (100644 blob B1)
└── src         (040000 tree S1)

S1 (subtree)
└── app.py      (100644 blob B2)
```

If you add a new file `LICENSE` at the root, Git makes a **new root tree** with an extra entry; if you edit `src/app.py`, Git makes a **new blob** for the file and a **new subtree** for `src`, and a **new root tree** referring to that new subtree.

---

### 🧰 Inspecting trees (handy commands)

```bash
# Show tree entries (names only)
git ls-tree --name-only <commit-or-tree>

# Show full entries (mode, type, hash, name)
git ls-tree <commit-or-tree>

# Recursive listing
git ls-tree -r <commit>

# Print the raw tree object
git cat-file -p <tree_hash>

# See which tree a commit points to
git cat-file -p <commit_hash>   # look for the `tree <id>` line
```

---

### ⚠️ Gotchas

* 🧷 **Renames** aren’t stored as metadata; they’re inferred by comparing trees between commits
* 🪟 **Executable bit**: Windows may not preserve `100755`; Git tracks it in the tree regardless
* 🔗 **Symlinks**: stored as blob (link text) with mode `120000` in the tree
* 🧩 **Submodules**: recorded as `160000` gitlink entries (hash of the submodule’s commit)

---

### 👶 Layman Explainer — Trees Made Simple

* Think of a **tree** as the **folder’s table of contents** 📂:
  each row = *name → where to find the bytes (blob) or subfolder (tree), plus a mode*.
* Change any row (rename a file, new blob ID after editing, new subfolder) → the folder gets a **new tree ID**.
* If nothing in that folder changes, the **same tree ID** is reused in future commits.

---

### 🧭 Project structure across 3 commits — how trees change

We’ll reuse a nested folder to show **subtree reuse**.

```
main
└─ C3  (latest)
   └─ parent → C2
      └─ parent → C1
```

**C1 — initial**

```
Root T1
├── README.md       → (100644 blob B1)
└── src (S1)        → (040000 tree)
    └── app.py      → (100644 blob B2)
```

**C2 — add LICENSE at root**

```
Root T2  (new root because entries changed)
├── LICENSE         → (100644 blob B3)   # added
├── README.md       → (100644 blob B1)   # unchanged
└── src (S1)        → (040000 tree)      # subtree reused
```

**C3 — edit src/app.py**

```
S2 (new subtree for src)
└── app.py          → (100644 blob B4)   # new blob for edited content

Root T3 (new root referencing S2)
├── LICENSE         → (100644 blob B3)   # unchanged
├── README.md       → (100644 blob B1)   # unchanged
└── src (S2)        → (040000 tree)      # subtree changed
```

🧠 **What changed?**

* Root trees: **T1 → T2 → T3** (root changes when entries at root change)
* Subtree `src`: **S1 → S1 → S2** (only changes when files under `src/` change)
* Blobs: `app.py` **B2 → B2 → B4**; others unchanged

✅ **Takeaways**

* Editing a file only recreates the **tree objects along its path** (the file’s subtree and the root), not unrelated trees
* Adding/removing/renaming at a directory causes a **new tree** for that directory (and parents up to root)

---

### 🧠 One‑liner

**Tree = the folder’s map: a hashed list of names → (mode, object, type), reused when unchanged, replaced when any entry changes.**
