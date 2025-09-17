📘 Notes on Git & Version Control

---

## 1. Before Git – The Problem Era

### 🔹 Local Storage (No VCS)

Developers saved files as `project_v1`, `project_v2_final`, etc.

**Issues:**

* ❌ No version history
* ❌ Rollback impossible
* ❌ Overwrites
* ❌ No accountability

### 🔹 Early Version Control Systems (VCS)

**RCS (Revision Control System, 1982)**

* Tracked file changes as deltas.
* Worked only locally.
* ⚠️ Limitation: No collaboration.

**CVS (Concurrent Versions System, 1986)**

* Centralized repository allowed collaboration.
* **Limitations:**

  * ❌ Single point of failure (server crash = work lost).
  * ❌ Poor branching & merging.
  * ❌ No offline commits.

**SVN (Subversion, 2000)**

* Improvement over CVS: atomic commits, directory versioning.
* **Limitations:**

  * ❌ Still centralized.
  * ❌ Server required for all operations.

---

## 2. What is Git?

* **Git** = Distributed Version Control System (DVCS).
* Created in **2005 by Linus Torvalds** for Linux kernel.
* Every developer has a **full copy** of the repo (code + history).

✅ **Advantages:**

* 📜 Version history
* ⏪ Rollback to any commit
* 🌍 Distributed (no single point of failure)
* 📶 Offline commits
* 🌲 Powerful branching & merging
* 👤 Accountability (author, timestamp, message for each commit)

---

## 3. Git Features

### 3.1 Version History & Commits

Each commit stores:

* 📝 Code changes
* 📌 Metadata (who, when, why)

You can restore project to any **specific commit**.

**Example:**

* Dev1 → Feature F1 → Commit C1
* Dev2 → Feature F2 → Commit C2
* Dev3 → Feature F3 → Commit C3

---

### 3.2 Branching & Multiple Versions

* Developers can create **branches** for isolated work.
* Main branch remains stable.

**Example:**

* 🌳 Main branch → stable code
* Dev1 → works on new feature in Branch D1
* Dev2 → Branch D2
* Dev3 → Branch D3

Later, branches are merged → teamwork without overwrites.

---

## 4. Git vs GitHub/GitLab

* **Git** = SCM (Source Code Management) tool (local + distributed).
* **GitHub / GitLab / Bitbucket** = Platforms to **host Git repositories**.

✅ **Functions of GitHub/GitLab:**

* ☁️ Store repositories online
* 🤝 Enable team collaboration
* 🔄 Provide features like PRs (Pull Requests), CI/CD, issue tracking
* 🔐 Keep source code safe & accessible from anywhere

---

## 5. Git Workflow Stages

Git has **four main stages** where files move through during development:

### 5.1 Local (Working Directory)

* Where files are **created/edited**.
* Example: `feature.java` created locally.
* At this stage, Git does **not know** about the file.

---

### 5.2 Staging Area (Index)

* Add file to staging area using:

  ```bash
  git add feature.java
  ```
* File becomes **tracked** → Git is now aware of changes.
* You can prepare multiple files for the next commit.

---

### 5.3 Commit (Local Repository)

* Save changes into local repository with a commit message:

  ```bash
  git commit -m "Added new feature"
  ```
* Each commit = snapshot of code + metadata (who, when, why).
* Commits help rollback or review changes later.

---

### 5.4 Push (Remote Repository)

* Upload commits from local repository to remote (GitHub/GitLab/Bitbucket):

  ```bash
  git push origin main
  ```

  * **origin** = remote repository URL
  * **main** = branch name
* This makes your code available to collaborators.

✅ **Flow:**
Working Directory → `git add` → Staging Area → `git commit` → Local Repo → `git push` → Remote Repo
