📸 **What a snapshot really is**

A Git **snapshot** is a **complete picture of your project** at one moment in time (a **commit**). It doesn’t duplicate unchanged bytes; it **points** to what already exists.

* 🗂️ A snapshot (commit) points to a **tree** (folder state), and that tree points to the **blobs** (file contents).
* 🧭 It also stores **who** made it, **when**, the **message**, and the **parent commit(s)**.
* 💡 Unlike old VCS that stored only *deltas*, Git snapshots describe the **full state**. Unchanged files simply **reuse** the same blob IDs — so it’s **space‑efficient**.

---

### 🔑 Key points

* 🧱 **Commit = snapshot** of the entire project (via a tree).
* 🌳 **Tree** lists filenames/modes and links to blobs/trees.
* 📦 **Blob** holds the actual file bytes.
* 👥 **Parents** link snapshots into history (one parent for normal commits, two+ for merges).
* ⚡ **Efficient:** Unchanged files → same blob IDs; only changes create new blobs/trees/commit IDs.

---

### 💬 Q\&A: Is a snapshot a full copy of all files?

**Short answer:** **Logically yes**, **physically not duplicated.**

* Git records the **exact set of object IDs** (tree + blobs) that represent the project.
* If a file didn’t change, the snapshot **reuses** the **same blob hash** from the previous commit — no extra bytes are stored.

---

### 🧪 Example — three snapshots (commits)

```
main
└─ C3  (latest)
   └─ parent → C2
      └─ parent → C1
```

**C1 — initial snapshot**

```
Commit: C1
Tree:   T1
├── README.md   → Blob B1  ("Hello")
└── src/app.py  → Blob B2  ("print('hi')\n")
```

**C2 — add LICENSE (others unchanged)**

```
Commit: C2
Tree:   T2
├── README.md   → Blob B1  (unchanged)
├── src/app.py  → Blob B2  (unchanged)
└── LICENSE     → Blob B3  ("MIT License…")
```

**C3 — edit README.md (only README changes)**

```
Commit: C3
Tree:   T3
├── README.md   → Blob B4  ("Hello Git")   # new blob replaces B1
├── src/app.py  → Blob B2  (unchanged)
└── LICENSE     → Blob B3  (unchanged)
```

🧠 **What this shows**

* Snapshots **C1 → C2 → C3** each record the **entire project state**.
* Only files that **change** get new blob IDs; everything else **reuses** prior blobs.

---

### 🧰 Inspecting snapshots (handy commands)

```bash
# Show commit metadata + diff to parent
git show <commit>

# Show just the files present in a snapshot (no diff)
git ls-tree --name-only -r <commit>

# Full tree entries (modes + object IDs)
git ls-tree -r <commit>

# Print the raw commit object fields (tree, parent, author, message)
git cat-file -p <commit>

# See which commit introduced a specific line (time‑travel on a file)
git blame path/to/file
```

---

### 🆚 Why snapshots (not deltas)?

* 🚀 **Speedy branching/merging** – operations work on immutable snapshots.
* 🧩 **Reliability** – any bit flip changes object IDs; corruption is detectable.
* 🌍 **Distributed** – identical content has identical IDs across machines.
* 🧮 **Simple math** – compare two snapshots to compute diffs when needed.

> Under the hood, Git packs objects and may delta‑compress in packfiles for storage efficiency, but the **data model** is still **snapshots** referencing content by hash.

---

### ⚠️ Gotchas & notes

* 🧷 **Working directory vs snapshot:** your current files may differ from the last snapshot until you commit.
* 🔗 **Renames:** Git detects renames heuristically when comparing snapshots; the snapshot itself just records filenames at that time.
* 🧩 **Submodules:** recorded as **gitlink** entries (pointing to another repo’s commit).

---

### 🧠 One‑liner

**Snapshot = a commit’s complete picture of the project (via tree → blobs), reusing unchanged content to stay fast and space‑efficient.**

---

## 🧭 Project structure across 3 commits — how snapshots evolve

```
C1: tree T1 → { README:B1, src/app.py:B2 }
C2: tree T2 → { README:B1, src/app.py:B2, LICENSE:B3 }
C3: tree T3 → { README:B4, src/app.py:B2, LICENSE:B3 }
```

✅ **Takeaways**

* Each commit is a **full snapshot** (tree + metadata + parent links).
* **Only changed files** cause new blobs/trees; unchanged files **reuse** their IDs.
* Rolling back = point your branch back to a **prior snapshot** or create a new commit that **reverts** changes.
