# 🌐 Git Hosting Setup Guide (GitHub, GitLab, Bitbucket)

This guide covers:  
✅ Creating accounts  
✅ Creating your first repository  
✅ Setting origin  
✅ SSH key setup  
✅ Pushing from local host  

---

## 📝 1. Create Your Account

- **GitHub:** https://github.com/join  
- **GitLab:** https://gitlab.com/users/sign_up  
- **Bitbucket:** https://bitbucket.org/account/signup/  

👉 Verify your email to activate the account.  

---

## 📂 2. Create Your First Repository

### GitHub  
1. Click ➕ → **New repository**.  
2. Name: `my-first-repo`.  
3. Choose Public/Private.  
4. Leave “Initialize with README” **unchecked** (important for pushing an existing repo).  

### GitLab  
1. **Projects → New Project → Create blank project**.  
2. Name: `my-first-repo`.  
3. Leave “Initialize repository with README” **unchecked**.  

### Bitbucket  
1. **Repositories → Create repository**.  
2. Name: `my-first-repo`.  
3. Uncheck **Include a README**.  

⚡ **Note:** On GitHub, you can also push **directly from your local repo** even if you didn’t create a repo first (GitHub auto-creates one when you push if the name matches your account). GitLab/Bitbucket require creating the repo before pushing.  

---

## 💻 3. Create a Local Repository

```bash
# Initialize repo
git init my-first-repo
cd my-first-repo

# Add a file
echo "# My First Repo" > README.md
git add README.md
git commit -m "Initial commit"
```

---

## 🔑 4. Set up SSH (Recommended)

1. Generate SSH key:  
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```
   (Press enter to save in `~/.ssh/id_ed25519`)  

2. Copy public key:  
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```

3. Add key to platform:  
   - **GitHub:** Settings → SSH and GPG Keys → New SSH Key.  
   - **GitLab:** Preferences → SSH Keys → Add key.  
   - **Bitbucket:** Personal settings → SSH Keys → Add key.  

4. Test connection:  
   ```bash
   ssh -T git@github.com
   ssh -T git@gitlab.com
   ssh -T git@bitbucket.org
   ```

---

## 🔗 5. Add Remote Origin

### GitHub  
```bash
git remote add origin git@github.com:USERNAME/my-first-repo.git
```

### GitLab  
```bash
git remote add origin git@gitlab.com:USERNAME/my-first-repo.git
```

### Bitbucket  
```bash
git remote add origin git@bitbucket.org:USERNAME/my-first-repo.git
```

---

## 🚀 6. Push to Remote

```bash
git branch -M main
git push -u origin main
```

---

## ⚡ Special Case — GitHub Auto Repo Creation

Unlike GitLab/Bitbucket, GitHub allows you to:
- Create a local repo.  
- Run `git push` with a **new remote**.  
- GitHub will prompt to create the repo if it doesn’t exist.  

Example:  
```bash
git remote add origin git@github.com:USERNAME/my-new-repo.git
git push -u origin main
```

Even if no repo exists yet, GitHub can auto-create it on first push if permissions allow.  

---

## ✅ TL;DR

1. Make account.  
2. Create repo (except GitHub can skip).  
3. `git init`, add files, commit.  
4. Setup SSH keys.  
5. `git remote add origin ...`  
6. `git push -u origin main` 🚀  
