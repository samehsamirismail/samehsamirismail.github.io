<div align="center">

<img src="assets/readme-banner.svg" alt="Sameh Samir Ismail, Senior Business Analyst and Solution Architect" width="100%">

<br><br>

[![Live site](https://img.shields.io/badge/Live_site-samehsamirismail.github.io-2563eb?style=for-the-badge&logo=githubpages&logoColor=white)](https://samehsamirismail.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-samehsamirismail-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/samehsamirismail)
[![GitHub](https://img.shields.io/badge/GitHub-samehsamirismail-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/samehsamirismail)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

</div>

## Overview

This repository holds the source of my personal portfolio site.

I am a senior business analyst and solution architect based in Riyadh. For more than 20 years I have worked on banking and government systems in Saudi Arabia, for SNB, SNB Capital, Al Rajhi Bank, Bank Al Jazira, SASO and the General Court of Audit. Today I am Manager of EPM Processes and Standards at EJADA.

The site puts that work on one page: my background, the roles I have held, selected projects, skills and certifications.

<div align="center">
  <a href="https://samehsamirismail.github.io">
    <img src="images/Profile_1200x630_v2.png" alt="Preview card of the portfolio site" width="720">
  </a>
</div>

## Contents

- [Site sections](#site-sections)
- [Built with](#built-with)
- [Repository structure](#repository-structure)
- [Run it locally](#run-it-locally)
- [Deployment](#deployment)
- [Contact](#contact)

## Site sections

| Section | What it shows |
|---|---|
| About | Background, quick facts and education (B.Sc. Computer Science, Alexandria University) |
| Experience | Roles from my current position at EJADA back to my years at SNB |
| Projects | Selected work, including CARNECTED, our runner-up entry at the Junction 2018 hackathon in Helsinki |
| Skills | Business analysis, process modeling, architecture and presales, delivery and PMO, data and AI, and platforms |
| Certifications | TOGAF 9, Certified ScrumMaster, ITIL Foundation, Google Cloud Digital Leader, Microsoft certifications and recent AI courses |
| Contact | LinkedIn and GitHub links |

## Built with

The site is a single `index.html` file with its own CSS. It has no JavaScript and no build step, so there is nothing to install. The only outside resource is the [Inter](https://fonts.google.com/specimen/Inter) font from Google Fonts.

It uses a dark theme with blue accents. The layout changes at 860 and 560 pixels wide for tablets and phones, and animations turn off for visitors who ask for reduced motion.

## Repository structure

```
samehsamirismail.github.io/
├── index.html               # The whole site: markup and styles
├── profile.jpg              # Profile photo
├── favicon.png              # Browser tab icon
├── apple-touch-icon.png     # Icon for iPhone and iPad home screens
├── images/                  # Project photos and the link preview image
└── assets/
    └── readme-banner.svg    # Banner at the top of this README
```

`images/Profile_1200x630_v2.png` is the preview card that LinkedIn and other sites show when someone shares the link.

## Run it locally

Open `index.html` in any browser. To see it the way GitHub Pages serves it, start a local web server from the repository folder:

```bash
git clone https://github.com/samehsamirismail/samehsamirismail.github.io.git
cd samehsamirismail.github.io
python -m http.server 8000
```

Then open http://localhost:8000.

## Deployment

GitHub Pages publishes the `main` branch to [samehsamirismail.github.io](https://samehsamirismail.github.io). A change pushed to `main` goes live within a few minutes.

## Contact

The best way to reach me is a message on [LinkedIn](https://www.linkedin.com/in/samehsamirismail). My other projects are on [GitHub](https://github.com/samehsamirismail).

<div align="center">
<sub>© Sameh Samir Ismail. The text and photos on this site are my own. Please ask before reusing them.</sub>
</div>
