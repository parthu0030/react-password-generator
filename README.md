# React Password Generator

A random password generator built with React, with adjustable length, optional numbers and symbols, and one-click copy.

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Status](https://img.shields.io/badge/status-learning%20project-lightgrey?style=flat)

**Live demo:** https://parthu0030.github.io/react-password-generator/

## Overview

Practice project for the React hooks `useState`, `useCallback`, `useEffect` and `useRef`.
A new password is generated automatically whenever the length or character options change.

## Features

- Length slider (6 to 15 characters)
- Toggles for numbers and special characters
- Regenerates instantly when any option changes
- Copy-to-clipboard button with "Copied!" feedback

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI | React 19 (`useState`, `useCallback`, `useEffect`, `useRef`) |
| Styling | Tailwind CSS 4 |
| Build | Vite 7, ESLint 9 |

## Run locally

Requires Node.js 20 or newer.

```bash
git clone https://github.com/parthu0030/react-password-generator.git
cd react-password-generator
npm install
npm run dev        # starts Vite on http://localhost:5173
```

Other scripts: `npm run build` (production build to `dist/`), `npm run preview`, `npm run lint`.

## Deployment

Every push to `main` is built and published to GitHub Pages by
[`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml). The workflow passes
`--base=/<repo-name>/` to `vite build`, so the local dev server is unaffected.

## Known limitations

- Uses `Math.random()`, which is not cryptographically secure. A real password tool should use
  `crypto.getRandomValues()`.
- The generation loop has an off-by-one, so the output can differ by one character from the
  selected length. Planned fix.

## What I learned

- Memoising functions with `useCallback` and re-running them from `useEffect`
- Using `useRef` to select the text of an input
- The Clipboard API (`navigator.clipboard.writeText`)

---

Built by **Parth Panchal** · [GitHub](https://github.com/parthu0030) · [LinkedIn](https://www.linkedin.com/in/panchal-parth-5414b6320)
