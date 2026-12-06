# John Paul Soriano, MIT — Portfolio Website

A fast, responsive, zero-dependency static portfolio built with semantic HTML5, modern CSS (with dark/light themes), and vanilla JavaScript. Ready to deploy directly to GitHub Pages.

## Local Preview

Open `index.html` directly in your browser, or run a local server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Quick Customizations

1. **Add your headshot**: Place your photo at `assets/headshot.jpg`, then uncomment the `<img>` tag inside `.avatar` in `index.html` and remove the `.avatar-initials` span.
2. **Add App Store / Play Store / Dev Path links**: In `index.html`, replace the `.pill-badge` spans for *Expend Diary*, *STEP LMS*, *Student Portal*, *Attendance Monitoring (ISUdD)*, and *Dev Path* with `<a href="..." class="pill-link">` links.
3. **Deploy to GitHub Pages**: Push this folder to your `my-portfolio` repository and enable GitHub Pages on the `main` branch (`https://sorianojp.github.io/my-portfolio/`).
