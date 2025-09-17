# 🐙 Git Installation Guide (Windows, macOS, Linux/Unix)

Git is a distributed version control system that works across all major
operating systems.\
Below are the installation steps for each platform, along with the
difference between **Standalone** and **Portable** editions.

------------------------------------------------------------------------

## ⚖️ Standalone vs Portable Git

-   **Standalone Installer:**\
    Installs Git system-wide, adds to PATH, integrates with Explorer and
    IDEs.\
    ✅ Best for personal or dev machines.

-   **Portable Edition:**\
    Extract-and-run version (no installation).\
    🚀 Useful in restricted environments where you **cannot install
    apps** (corporate workstations, school labs).\
    Can run directly from a USB drive.

------------------------------------------------------------------------

## 🪟 Windows

🔗 [Download Git for Windows](https://git-scm.com/download/win)

### Options:

-   **Standalone Installer (Recommended):**\
    👉 [Git for Windows x64 Setup](https://git-scm.com/download/win)\
    👉 [Git for Windows ARM64 Setup](https://git-scm.com/download/win)

-   **Portable ("Thumbdrive Edition"):**\
    👉 [Git for Windows x64 Portable](https://git-scm.com/download/win)\
    👉 [Git for Windows ARM64
    Portable](https://git-scm.com/download/win)

-   **Using Winget:**

    ``` powershell
    winget install --id Git.Git -e --source winget
    ```

------------------------------------------------------------------------

## 🍎 macOS

🔗 [Download Git for macOS](https://git-scm.com/download/mac)

### Installation Methods:

-   **Homebrew:**

    ``` bash
    brew install git
    ```

-   **MacPorts:**

    ``` bash
    sudo port install git
    ```

-   **Xcode (ships with Git pre-installed):**\
    Install [Xcode](https://developer.apple.com/xcode/).

-   **Build from Source:**\
    Tarballs available on
    [kernel.org](https://www.kernel.org/pub/software/scm/git/).

------------------------------------------------------------------------

## 🐧 Linux / Unix

🔗 [Download Git for Linux/Unix](https://git-scm.com/download/linux)

### Popular Distros:

-   **Debian/Ubuntu:**

    ``` bash
    sudo apt-get install git
    ```

-   **Fedora:**

    ``` bash
    sudo dnf install git
    ```

-   **Arch Linux:**

    ``` bash
    sudo pacman -S git
    ```

-   **openSUSE:**

    ``` bash
    sudo zypper install git
    ```

-   **Alpine:**

    ``` bash
    sudo apk add git
    ```

👉 More instructions for other distros: [Git SCM
Downloads](https://git-scm.com/download/linux)

------------------------------------------------------------------------

## ✅ Verify Installation

Run:

``` bash
git --version
```

Expected output (example):

    git version 2.51.0

------------------------------------------------------------------------

✨ Now you're ready to use Git on your OS!
