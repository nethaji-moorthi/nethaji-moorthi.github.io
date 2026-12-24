# Nethaji Moorthi: Portfolio

Personal portfolio website of Nethaji Moorthi, Senior Lead Software Engineer and Java full stack developer based in Chennai, India. It is a single-page static site covering skills, work experience, a featured project, certifications, education and contact details.

Built with plain HTML, CSS and JavaScript, with no framework, dependencies or build step.

## Features

- Dark and light themes, with the visitor's choice saved in the browser
- Responsive layout with a mobile menu
- Typing effect, scroll-reveal animations and animated counters
- Scroll progress bar and active section highlighting in the navigation
- Reduced-motion styles for visitors who prefer less animation
- Downloadable resume (PDF)

## Run locally

Open `index.html` in a browser, or serve the folder with any static server. For example, with Python installed:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

The fonts (Inter and JetBrains Mono) load from Google Fonts, so they need an internet connection.

## Project structure

```text
.
├── index.html                      # All page content
├── css/
│   └── style.css                   # Themes, layout and responsive styles
├── js/
│   └── main.js                     # Theme toggle, menu, typing effect, animations
└── assets/
    ├── profile.jpg                 # Profile photo
    └── Nethaji_Moorthi_Resume.pdf  # Resume behind the download button
```

## Updating the site

| To change | Edit |
| --- | --- |
| Text, experience, skills, projects or links | The matching section in `index.html` |
| Rotating job titles in the hero | The `roles` array in `js/main.js` |
| Counter values in the About section | The `data-count` attributes in `index.html` |
| Colors | The CSS variables at the top of `css/style.css` |
| Default theme | `data-theme` on the `<html>` tag in `index.html` (`dark` or `light`) |
| Photo or resume | Replace the file in `assets/`, keeping the same name |

## Deployment

Upload the folder as is to any static host, such as GitHub Pages, Netlify or an S3 bucket. No build command is needed, and `index.html` must stay at the root of the published folder.

## Contact

- [LinkedIn](https://www.linkedin.com/in/nethaji-moorthi-a069aa38/)
- [GitHub](https://github.com/nethaji-moorthi/)
