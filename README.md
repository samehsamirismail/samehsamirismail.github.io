# samehsamirismail.github.io

The source of my personal portfolio site, live at [samehsamirismail.github.io](https://samehsamirismail.github.io).

I am Sameh Samir Ismail, a senior business analyst and solution architect in Riyadh. I have worked on banking and government systems in Saudi Arabia for more than 20 years. The site is a one-page summary of that work.

## What's on the page

- About me, with quick facts and education
- Experience, from my current role at EJADA back to my years at SNB
- Selected projects, including CARNECTED, our runner-up entry at Junction 2018 in Helsinki
- Skills, grouped by area: business analysis, process modeling, architecture and presales, delivery and PMO, data and AI, and platforms
- Certifications, including TOGAF 9, Certified ScrumMaster and Google Cloud Digital Leader
- Contact links

## How it's built

The whole site is one `index.html` file with its own CSS. It uses no framework, no build step and no JavaScript. The only outside resource is the Inter font from Google Fonts.

```
├── index.html          # The page
├── profile.jpg         # Profile photo
├── favicon.png         # Browser tab icon
├── apple-touch-icon.png
└── images/             # Project photos and the link preview image
```

`images/Profile_1200x630_v2.png` is the preview image that LinkedIn and other sites show when someone shares the link.

## Run it locally

Open `index.html` in a browser. To test it the way GitHub Pages serves it, run a local server from the repository folder:

```bash
python -m http.server 8000
```

Then go to http://localhost:8000.

## Publishing

GitHub Pages publishes the `main` branch. A change pushed to `main` is live within a few minutes.

## Contact

- LinkedIn: [linkedin.com/in/samehsamirismail](https://www.linkedin.com/in/samehsamirismail)
- GitHub: [github.com/samehsamirismail](https://github.com/samehsamirismail)
