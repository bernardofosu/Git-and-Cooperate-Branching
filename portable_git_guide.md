# 🧳 Portable Git Explained

Portable Git is a special **self-contained edition** of Git designed for
locked-down or mobile environments.\
It doesn't require admin rights or installation --- everything runs from
a single extracted folder.

------------------------------------------------------------------------

## 📦 What's Inside Portable Git?

When you download the **Portable ("thumbdrive edition")**, you get: - 📂
`bin/` → git.exe and tools\
- ⚙️ `etc/` → default configs\
- 📚 `usr/` → libraries Git depends on

✅ No installation, ✅ no registry writes.\
Just **extract and run** `git-bash.exe` or `bin/git.exe`.

------------------------------------------------------------------------

## 📂 Path Behavior

### ▶️ Run directly

``` bash
D:\GitPortable\bin\git.exe status
```

Works fine, but you must type the full path unless inside that folder.

### ⏳ Add PATH temporarily (session only)

``` cmd
set PATH=D:\GitPortable\bin;%PATH%
git --version
```

👉 Works only until you close the terminal.

### ♾️ Add PATH permanently (optional, user/system)

-   Windows: Control Panel → Env Vars → add `D:\GitPortable\bin`\
-   Linux/macOS: add to `~/.bashrc` or `~/.zshrc`\

``` bash
export PATH="$HOME/GitPortable/bin:$PATH"
```

------------------------------------------------------------------------

## 🚀 Use Cases

-   🏢 Corporate workstations (no admin rights)\
-   💾 Run from USB drive → Git anywhere\
-   🔄 Test multiple Git versions without overwriting system install

------------------------------------------------------------------------

## ⚠️ Limitations

-   ❌ No automatic PATH → must configure manually\
-   ❌ No shell integration (e.g., "Git Bash Here")\
-   🔄 Updates = download new portable package\
-   📄 Configs like `.gitconfig` still live in user profile (unless
    overridden)

------------------------------------------------------------------------

## ⏱️ Temporary Session Behavior

When you run `git-bash.exe`: - PATH is updated **only inside that
shell** → you can run `git` normally\
- Once you close it, PATH disappears.

👉 So Portable Git = **temporary Git-enabled session** (unless you add
PATH).

------------------------------------------------------------------------

## 📌 Commits with Portable Git

-   Commits are saved in the repo's `.git/` folder.\
-   Portable Git itself **doesn't store commits**.

### Scenarios:

-   Repo on USB → commits travel with you.\
-   Repo on local disk → commits remain on that PC; Portable Git just
    reuses them.

✅ Commits stay safe --- they don't vanish when you close Portable Git.

------------------------------------------------------------------------

## ⚡ TL;DR

-   **Standalone Git** → permanent install, PATH set globally.\
-   **Portable Git** → no install, PATH temporary, perfect for
    restricted PCs or USB use.\
-   **Commits** live in your repo, not in the Git binary → always safe.
