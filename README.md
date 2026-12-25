# DiplomaByte — 2022 Regulation Smart Learning Portfolio

A single-page Bangla website showcasing **DiplomaByte**, a set of Google NotebookLM study notebooks for Diploma in Engineering (Computer Department) students, organised around the 2022 regulation syllabus.

## Features

- **3D ecosystem view:** a rotatable Three.js scene with clickable nodes and camera presets.
- **Notebook portfolio:** filter by free, 6th semester, 7th semester or non-departmental, and inspect each notebook in 3D.
- **Interactive demo:** flashcards, quiz, mind map and audio overview (Deep Dive / Debate) previews using DBMS examples.
- **Learning science section:** active recall, dual coding and cognitive load, with a retention chart.
- **Story and access guide:** the project timeline and four steps to get viewer access.

## Tech stack

- HTML, CSS and vanilla JavaScript in one file
- [Three.js](https://threejs.org/) 0.160.0
- [Chart.js](https://www.chartjs.org/) 4.5.1
- [Lucide](https://lucide.dev/) 1.43.0 icons
- Google Fonts: Noto Sans Bengali, Instrument Sans, Plus Jakarta Sans, Geist Mono

## Getting started

No build step or installation is needed. An internet connection is required for the libraries and fonts.

```bash
# Option 1: open index.html directly in a browser

# Option 2: serve it locally
python -m http.server 8000   # then visit http://localhost:8000
```

## Project structure

```
.
├── index.html   # markup, styles and scripts
└── README.md
```

## Deployment

Upload `index.html` to any static host, such as Vercel, Netlify or GitHub Pages.

## Live links

- https://diplomabyte.vercel.app
- https://sites.google.com/view/DiplomaByte

## Getting notebook access

1. Visit the website and choose your semester and subject.
2. Try the free notebooks (DBMS and non-departmental).
3. For premium notebooks, make a one-time bKash payment and send the transaction ID with your Gmail address.
4. After approval, open the notebook from "Shared with me" in Google Drive.

## Author

**Md. Alfaz Nawaz Khan Shrabon**, founder of DiplomaByte
