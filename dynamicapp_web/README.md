# Publishing `dynamicapp_web.py` as a Public Link (Free)

Because your web app is built with **Streamlit**, the easiest way to make it launchable by link directly from GitHub is **Streamlit Community Cloud** (100% free for public GitHub repositories).

---

## Step 1: Rename `requirements_web.txt` to `requirements.txt`
Streamlit Cloud automatically looks for a file named **`requirements.txt`** (it ignores `requirements_web.txt`).

Inside your `future_updates/dynamicapp_web/` folder, make sure you have these two files:
```text
future_updates/
└── dynamicapp_web/
    ├── dynamicapp_web.py
    └── requirements.txt       <-- renamed from requirements_web.txt
```

Double-check that `requirements.txt` contains:
```text
streamlit>=1.35
numpy>=2.0
pandas>=2.2.2
scipy>=1.13
matplotlib>=3.8
```

---

## Step 2: Push the Folder to GitHub
Commit and push `future_updates/dynamicapp_web/dynamicapp_web.py` and `future_updates/dynamicapp_web/requirements.txt` to your GitHub repository (on the `main` branch).

*(Make sure the repository is **Public** if you want anyone with the link to open it without signing in.)*

---

## Step 3: Deploy on Streamlit Community Cloud
1. Go to **[https://share.streamlit.io](https://share.streamlit.io)** and sign in with your **GitHub** account.
2. Click **Create app** (top-right) $\rightarrow$ **Deploy a public app from GitHub**.
3. Fill in the 4 fields:
   * **Repository:** select your GitHub repo (e.g. `username/effect-of-wing-sweep`).
   * **Branch:** `main`
   * **Main file path:** `future_updates/dynamicapp_web/dynamicapp_web.py`
   * **App URL (optional):** pick a clean link like `swept-wing-aeroelasticity.streamlit.app`
4. Click **Deploy!**.

Wait ~1–2 minutes while Streamlit installs the packages from `requirements.txt`. Once finished, your live URL is ready to share!

---

## Step 4: Add a One-Click Launch Badge to Your `README.md`
Paste this near the top of your repository's `README.md` (replacing `YOUR-APP-URL` with your actual Streamlit link):

```markdown
[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://YOUR-APP-URL.streamlit.app)
```

---

## Good to Know
* **Automatic updates:** Any time you push changes to `dynamicapp_web.py` on GitHub, the live web link updates automatically within seconds.
* **Sleep mode:** Free Streamlit Cloud apps go to sleep after ~24 hours of inactivity. Clicking the link wakes the app up automatically in ~10–15 seconds.