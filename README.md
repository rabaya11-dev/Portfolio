# Vensiel Rabaya | Portfolio

A single-page personal portfolio built with plain HTML, CSS, and JavaScript. No frameworks and no build step, so it opens in any browser.

## Features

- Responsive bento-style layout with a burgundy and cream theme
- Smooth-scrolling navigation with a sticky header
- Work experience section with clickable tabs
- Skills, education, and certifications sections
- Downloadable résumé
- Copy-email and call buttons
- Contact form that opens the visitor's email app with the message filled in

## Project Structure

```
portfolio/
├── index.html    # the whole site (HTML, CSS, JS)
├── profile.jpg   # profile picture
├── resume.docx   # résumé available for download
└── README.md
```

## Run Locally

**Option 1: VS Code (recommended)**

1. Open the project folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.

**Option 2: Open directly**

Double-click `index.html` to open it in your browser.

## Customize

All content lives in the `DATA` object inside the `<script>` tag at the bottom of `index.html`. Search for `EDIT YOUR CONTENT HERE`.

You can change:

- Name, tagline, and about text
- Work experience (add or remove entries in `experience`)
- Core and technical skills
- Education and certifications
- Email, phone, and location

To change colors, edit the CSS variables at the top of the `<style>` section:

```css
:root {
  --maroon: #5a1020;
  --cream:  #f6efe9;
  --gold:   #d9b27c;
}
```

To change the photo or résumé, replace `profile.jpg` or `resume.docx` and keep the same file names.

## Deploy

The site is static, so it can be hosted for free:

- **GitHub Pages:** go to Settings → Pages, choose the main branch and root folder, then save.
- **Netlify:** drag and drop the project folder at [app.netlify.com/drop](https://app.netlify.com/drop).
- **Cloudflare Pages:** connect the repo and leave the build command empty.

## Notes

- Fonts (Bebas Neue, Inter, Allura) load from Google Fonts, so an internet connection is needed to see them. Without one, the page falls back to default fonts.
- The contact form uses a `mailto:` link. To receive messages without relying on the visitor's email app, you can connect a form service such as Formspree.

## Contact

- Email: vensielrabaya@gmail.com
- Location: Davao City, Philippines
