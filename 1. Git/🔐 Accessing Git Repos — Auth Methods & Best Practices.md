🔐 **Accessing Git Repos — Auth Methods & Best Practices**

---

## 🚪 Ways to access a Git repo (GitHub/GitLab/Bitbucket)

1. 🔑 **SSH keys** (developer‑friendly)

* URL: `git@github.com:OWNER/REPO.git`
* Auth via **public/private key pair**; optional key passphrase
* Great for day‑to‑day dev machines; no secrets in commands

2. 🔒 **HTTPS + Personal Access Token (PAT)**

* URL: `https://github.com/OWNER/REPO.git`
* Use **token as the password** when prompted
* Choose **scopes/permissions** per token; can be **fine‑grained** & **expiring**

3. 🤝 **OAuth / SSO** (sign‑in & web/CLI flows)

* Used by web UI, CLIs, and some tools to obtain a short‑lived token after login

4. 🤖 **GitHub App / GitLab Application tokens** (automation)

* Installation‑scoped, **least‑privilege** permissions; ideal for bots/CI/CD

5. 📦 **Deploy keys** (SSH key attached to a *single repo*)

* Often **read‑only**; good for production pulls of a single repo

6. 🏭 **CI tokens / machine users**

* PAT or app tokens stored in CI **secrets** for automation; avoid real user accounts

> ✅ Pick the method that matches the scenario: **SSH for humans**, **App/CI tokens for automation**, **fine‑grained PATs** for tools that can’t use Apps.

---

## 🧯 Why password auth was removed for Git operations

* Basic username+password over HTTPS is **high risk** (password reuse, leaks, no scoping)
* Modern platforms enforce **2FA** and **token‑based** access instead
* Result: **per‑token scopes**, **revocation**, **expiry**, **auditability** → safer than raw passwords

---

## 🏷️ Why tokens are preferred

* 🎯 **Least privilege**: choose only the **scopes** you need (read‑only, repo‑specific, etc.)
* 🧨 **Blast‑radius control**: compromise of one token ≠ compromise of your whole account
* 🔄 **Rotation & expiry**: set **expiration**; rotate easily without changing your login
* 🛑 **Revocation**: click to **revoke** a token without disabling your account
* 📜 **Auditability**: many platforms show token **use** and **last used**

> ⚠️ **Copy your Personal Access Token when you create it — you won’t be able to see it again!**

---

## 🧪 Scopes & examples (GitHub focus)

* **repo** (classic) → read/write repo content
* **read\:packages / write\:packages** → packages
* **admin\:repo\_hook** → manage webhooks
* **delete\_repo** → **delete repository** (dangerous; avoid on general‑purpose tokens)
* **Fine‑grained PATs** → pick **specific repos** and **read/write** per area

**Recommendation:**

* Create **separate tokens** per use‑case (e.g., one for CI with **read repo**, another for publish with **write\:packages**)
* **Avoid** granting **`delete_repo`** unless the token’s only job is controlled deletion

Why avoid `delete_repo`?
If a token leaks, an attacker could **delete the repo** — which is **harder to recover**. With only write/push rights, damage is typically **revertible** (you can **force‑push or revert** to restore).

---

## 🧰 Quick how‑to

### SSH setup (once per machine)

```bash
ssh-keygen -t ed25519 -C "you@example.com"
# Add ~/.ssh/id_ed25519.pub to your platform (GitHub: Settings → SSH keys)
ssh -T git@github.com   # verify

git clone git@github.com:OWNER/REPO.git
```

### HTTPS with PAT (token used as password)

```bash
git clone https://github.com/OWNER/REPO.git
# Username: <your username>
# Password: <paste your PAT>
```

> 🚫 Avoid embedding tokens in URLs (they can leak in logs):
> `https://<token>@github.com/OWNER/REPO.git` ← **don’t do this**

### GitHub App for automation

* Install app onto needed repos/org
* CI retrieves **installation token** (short‑lived) via app credentials

---

## 🛡️ Token hygiene (must‑dos)

* ✅ **Least privilege** scopes; repo‑scoped where possible (fine‑grained PATs / Apps)
* ⏳ Set **expiration**; rotate routinely
* 🔐 Store in a **secret manager** (1Password, Keychain) or CI **secrets**
* 🧹 **Never commit** tokens; use `.gitignore` and pre‑commit hooks
* 📄 Review **audit logs / last used**; revoke when suspicious
* 🌐 Consider **IP allowlists** or **SSH CA** where supported

---

## 🧠 Layman explainer

Think of a **token** like a **hotel key card**: you can make it **room‑only**, **floor‑only**, or **all‑access**, and you can **deactivate** it instantly without changing your identity. A **password** is like a **master key**—too risky to hand out.

---

## 🧭 Decision guide

* 👩‍💻 **Local dev** → **SSH key**
* 🔁 **CLI/tool needing HTTPS** → **Fine‑grained PAT** with minimal scopes
* 🤖 **CI/CD & bots** → **GitHub App / CI token**, repo‑scoped, short‑lived
* 🚚 **Prod servers pulling one repo** → **Read‑only deploy key**

---

## ✅ One‑liners

* **Passwords are out**; **tokens/keys** are in
* Prefer **fine‑grained, expiring tokens**; **no `delete_repo`** on general tokens
* **Copy PAT once** at creation — you’ll **never see it again**
