📘 Git Internal Architecture & Objects

---

## 1. Git Objects Overview

Git stores everything in its internal database as **objects**. The main object types are:

* **Blob (Binary Large Object)** → stores file contents.
* **Tree** → stores directory structure (filenames + pointers to blobs/trees).
* **Commit** → snapshot of project at a point in time (points to a tree).
* **References (HEAD, Branches, Tags)** → pointers to commits.

---

## 2. Blob (Binary Large Object)

* Represents the **content of a file**.
* Git does not store file names here, only the file data.
* Identified by a **SHA-1 hash (40 characters)**.

**Example:**

```bash
1.txt → blob: 5b6c5e9f8c3c94a1...
```

📦 **Key Idea:** Two files with the same content = same blob (deduplication).

---

## 3. Tree Object

* Represents a **directory**.
* Stores **filenames + permissions + pointers** to blobs/other trees.

**Example Structure:**

```
tree: a1b2c3...
├── 1.txt (blob: 5b6c5e...)
├── 2.txt (blob: 7f8a9d...)
└── subdir (tree: d4e5f6...)
```

📦 **Key Idea:** The tree object is like a folder that organizes files.

---

## 4. Commit Object

* Represents a **snapshot** of the project at a specific time.
* Stores:

  * Author & committer info
  * Commit message
  * Pointer to **tree** (project state)
  * Parent commit(s) (for history)

**Example Commit:**

```
commit: f1a2b3...
Tree: a1b2c3...
Parent: e9f8d7...
Author: Nana <nana@example.com>
Message: "Added feature 1"
```

📦 **Key Idea:** Commits are snapshots, not diffs (unlike CVS/SVN).

---

## 5. Snapshots vs Deltas

* **Traditional VCS (CVS/SVN):** stores changes as **deltas** (differences).
* **Git:** stores complete **snapshots** of the project.
* Efficient because unchanged files are **referenced** (not duplicated).

**Example:**

```
Commit 1 → snapshot of files (1.txt)
Commit 2 → snapshot with changes (2.txt added, 1.txt unchanged → still points to old blob)
Commit 3 → snapshot with changes (3.txt added)
```

---

## 6. Example: How Files Map to Git Objects

### Step 1: Create a file

```bash
echo "Hello" > 1.txt
git add 1.txt
```

* Creates **blob object** for `1.txt`.
* SHA-1 generated (example: `5b6c5e...`).

### Step 2: Commit

```bash
git commit -m "Add 1.txt"
```

* Creates **tree object** (directory state).
* Creates **commit object** pointing to tree.

### Step 3: Add second file

```bash
echo "World" > 2.txt
git add 2.txt
git commit -m "Add 2.txt"
```

* New **blob** for `2.txt`.
* New **tree** (points to 1.txt blob and 2.txt blob).
* New **commit** (points to new tree, parent = previous commit).

---

## 7. Visualization of Git Architecture

```
Commit C2 (snapshot 2)
│
├── Tree T2
│   ├── 1.txt → Blob B1
│   └── 2.txt → Blob B2
│
└── Parent → Commit C1

Commit C1 (snapshot 1)
│
└── Tree T1
    └── 1.txt → Blob B1
```

📌 Each commit contains the actual code in the form of a **snapshot**.
📌 Under every snapshot there is a **tree** that lists all files (from previous ones + new ones).
📌 Under the tree, every file is stored in a hashed binary form called a **blob**.
📌 Every new commit also points to the **previous commit** (building a chain of history).

---

✅ **Summary:**

* **Blob** = File content
* **Tree** = Directory structure
* **Commit** = Snapshot + metadata
* **Refs (HEAD/Branches)** = Pointers to commits

This architecture makes Git **fast, reliable, and space-efficient**.
