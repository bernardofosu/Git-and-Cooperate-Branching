🧩 **Git Special Entries & Extensions (Printable Note)**

---

## 🧱 What these are

Some files in a Git tree aren’t plain files:

* **Submodules** are recorded as **gitlink** entries (mode **`160000`**) pointing to a **commit** in another repository.
* **Symlinks** are recorded as mode **`120000`** where the blob holds the **link target text**, not file contents.
* **.gitattributes** controls **text normalization**, **line endings**, and **filters** (incl. Git LFS pointers for large files).

These features let Git reference other repos, represent links, and manage content/line‑ending policies reliably across platforms.

---

## 🔑 Key points

* 🧩 **Submodule (160000 gitlink)**: tree entry whose *object id* is a **commit hash** from another repo; it does **not** store file bytes.
* 🔗 **Symlink (120000)**: tree entry pointing to a **blob** whose content is just the **path** the link should resolve to.
* 🧾 **.gitattributes**: per‑path rules controlling **text/binary**, **EOL conversion**, **diff/merge** drivers, and **clean/smudge filters**.
* 📦 **Git LFS**: stores a **small pointer file** in the repo; actual large content is stored outside Git and fetched on demand.

---

## 💬 Q\&A

* **Are submodules copied into my repo?** → No. Only the **commit id** (gitlink) is recorded; you must `git submodule update --init --recursive` to fetch their content.
* **Are symlinks real on Windows?** → Git records symlinks portably, but **creating real symlinks** depends on OS/permissions; Windows may need developer mode/admin.
* **Why do line endings change across machines?** → `.gitattributes` and `core.autocrlf` control normalization (store LF in Git; check out LF or CRLF as configured).
* **What is an LFS pointer?** → A small text file (e.g., starting with `version https://git-lfs.github.com/spec/v1`) that references the real content managed by LFS.

---

## 🧪 Examples (tree entries & objects)

### 1) Submodule (gitlink 160000)

```
# Tree shows mode/type for submodule path
$ git ls-tree HEAD vendor/lib
160000 commit 9f2c1e7...  vendor/lib
```

* The tree entry’s **object** is a **commit id** (`type commit`), not a blob.
* The **superproject** records *which commit* of the submodule it expects.

Common commands:

```bash
# Add a submodule
git submodule add https://example.com/other/repo.git vendor/lib

# Initialize/fetch/update to recorded commits
git submodule update --init --recursive

# Update submodule to latest on its branch (then commit the new gitlink)
(cd vendor/lib && git fetch && git checkout main && git pull)
git add vendor/lib && git commit -m "Bump submodule"
```

### 2) Symlink (mode 120000)

```
# Create a symlink and inspect
$ ln -s docs/guide.md GUIDE
$ git add GUIDE && git commit -m "Add symlink"
$ git ls-tree HEAD
120000 blob e1ab4c...  GUIDE
```

* The blob’s **content** is just `docs/guide.md` (the **target text**):

```bash
git cat-file -p e1ab4c...
# -> docs/guide.md
```

### 3) .gitattributes (line endings, filters, diff/merge)

```
# .gitattributes examples
*.sh      text eol=lf
*.bat     text eol=crlf
*.png     binary
*.md      text diff=markdown
assets/** filter=lfs diff=lfs merge=lfs -text
```

* `text eol=...` → normalize to LF in Git; convert on checkout.
* `binary` → no EOL conversions; diff/merge as binary.
* `filter=<name>` → enable custom **clean/smudge** filters.
* LFS rules (`filter=lfs diff=lfs merge=lfs`) mark paths to be handled by Git LFS.

---

## 🧰 Handy commands

```bash
# Inspect tree entries and modes
git ls-tree -r --full-tree HEAD

# Print raw object (blob/commit) for a path
git cat-file -p HEAD:path/to/item

# Submodules lifecycle
git submodule status
git submodule update --init --recursive

# Attributes in effect for a path
git check-attr -a -- path/to/file

# See text/binary & EOL handling
git config core.autocrlf
```

---

## ⚠️ Gotchas & safety

* 🔁 **Submodule drift**: updating submodule content requires committing the **new gitlink** in the superproject; teammates must update submodules too.
* 🚪 **Detached submodules**: Submodule repos can be checked out at detached commits per the gitlink; be explicit when bumping.
* 🪟 **Symlink support**: On Windows, symlink creation may require admin or Developer Mode.
* 🧵 **EOL conflicts**: Mixing `core.autocrlf` and `.gitattributes` inconsistently can cause noisy diffs; prefer **`.gitattributes`** for per‑path control.
* 📦 **LFS pointers in history**: Without LFS installed, you’ll see pointer files instead of real content.

---

## 👶 Layman explainer

* **Submodule**: a **bookmark** to a specific **commit** in another repo; your repo remembers *which exact version* of that dependency to use.
* **Symlink**: a **shortcut file** whose content is just “where to go.”
* **.gitattributes**: the **rulebook** for how files should be stored and presented (text/binary, line endings, special filters like LFS).
* **Git LFS**: keeps **big files** elsewhere; your repo stores a **pointer** so clones stay fast and small.

---

## 🧭 Mini project snapshot (mixing special entries)

```
Commit C3
Tree T3
├── .gitattributes      (100644 blob A1)
├── README.md           (100644 blob B1)
├── assets/logo.png     (100644 blob LFS_PTR)   # tracked via LFS rules
├── GUIDE               (120000 blob S1)        # symlink → docs/guide.md
└── vendor/lib          (160000 commit 9f2c1e7) # submodule pin
```

* Changing `vendor/lib`’s commit → **new gitlink** in tree
* Changing the symlink target text → **new blob** for `GUIDE`
* Changing `.gitattributes` or line‑ending rules → may alter how working files are **checked out**, not their **stored blobs** (which keep canonical bytes)

---

## 🧠 One‑liners

* **Submodule (160000)**: tree entry pointing to a **commit** in another repo
* **Symlink (120000)**: tree entry whose blob is the **target path text**
* **.gitattributes**: per‑path **policy** for text/binary, EOL, filters (incl. **Git LFS**)
