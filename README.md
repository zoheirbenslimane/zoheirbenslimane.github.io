# Zouhair Bensliman — Portfolio Website

A clean, modern, responsive static portfolio website built with pure HTML, CSS, and vanilla JavaScript—ready to host directly on **GitHub Pages** with zero build tools or dependencies.

## Project Structure

```text
.
├── index.html                                  # Main portfolio page
├── styles.css                                  # Light/dark theme & responsive layout
├── script.js                                   # Theme toggle, mobile nav, scroll reveal, copy email & lightbox
├── assets/
│   └── projects/
│       ├── tadbeerschool-1.jpg                 # TadbeerSchool SaaS screenshot 1
│       ├── tadbeerschool-2.jpg                 # TadbeerSchool SaaS screenshot 2
│       ├── tadbeerschool-3.jpg                 # TadbeerSchool SaaS screenshot 3
│       └── ferrero-club.jpg                    # Ferrero Football Club screenshot
├── .nojekyll                                   # Disables Jekyll processing on GitHub Pages
└── README.md
```

## Deploy to GitHub Pages

1. **Create a GitHub repository** (e.g., `portfolio` or `<your-username>.github.io`).
2. **Push these files** to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Add personal portfolio website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. **Enable GitHub Pages**:
   - Open your repository on GitHub and go to **Settings → Pages**.
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Select the **`main`** branch and **`/ (root)`** folder, then click **Save**.
4. Wait 1–2 minutes and open the live URL shown at the top of the Pages settings page:
   - `https://<your-username>.github.io/<your-repo>/` (or `https://<your-username>.github.io/` if named `<your-username>.github.io`).
