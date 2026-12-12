# Buge Studio Website

This repository contains the source of the official Buge Studio website, published at https://bugestudio.website. The site is a static collection of HTML, CSS and JavaScript files served by GitHub Pages. There is no build step, package manager or framework involved. Each page can be edited in place and becomes live once the change is pushed to the main branch.

## Overview

Buge Studio builds focused, open tools for Android, Linux and Windows. The website is the public entry point for those tools. It introduces the studio, documents each application, shows screenshots, links to the latest release and explains how the work can be supported. The interface follows Material Design 3, with shared tokens for color, typography and shape so that pages stay consistent across the site.

## Software

- Buge App Manager is an Android tool for app and permission management. It works without root and relies on Shizuku for advanced operations.
- Buge Files is an Android file manager built with Material Design 3 Expressive. It covers browsing, copying, moving, renaming, deleting and storage analysis.
- Buge Code Integrator is an Android application that merges source files into a single text file. It includes a folder tree, filters, dark theme and automatic exclusion of build folders.
- Zynox (ZynoxAI) is a cross-platform command line tool that turns natural language into files, folders and commands. It supports GPT, Gemini, Grok and DeepSeek and runs on Linux, macOS, Windows and Termux.

Each product has a dedicated landing page with a summary, feature cards, a screenshot gallery and download or GitHub links. A combined listing is available on the softwares page, and Buge Store provides an open-source app catalogue with search and dynamic loading.

## Pages and content

The English site lives at the repository root. The home page introduces the studio and highlights current products. The softwares page lists all applications. Dedicated pages cover each product, and the store page presents an open-source app catalogue. The support page describes donation options, the thanks page credits contributors, and a custom 404 page handles missing routes. The header, footer, theme control and social links are shared so navigation stays uniform across pages.

## Localization

The site is available in five languages. English is served from the root, and translated copies live under `/de-DE` (German), `/re-RU` (Russian), `/tr-TR` (Turkish) and `/zh-CN` (Simplified Chinese). Each locale contains the full set of pages and follows the same asset layout. The language selector in the footer links directly between equivalent pages using absolute URLs on bugestudio.website. When a page changes, the matching files in every locale should be updated as well so the versions do not drift.

## Theme and interface

Styling is based on Material Design 3. Color roles are defined as CSS custom properties, which lets the light, dark and medium or high contrast variants share the same markup. On first load a short inline script checks the operating system color scheme and applies the dark theme when appropriate. The footer exposes a theme selector for the current page. Dropdown behavior, theme switching and language switching are implemented in a small shared script (`js/main.js`).

## Automated release tracking

Two GitHub Actions workflows keep download links current without manual editing. `.github/workflows/update-appmanager.yml` tracks the Buge-App-Manager repository and `.github/workflows/update-files.yml` tracks Buge-Files. Both run every hour and can also be started manually through `workflow_dispatch`. Each workflow requests the latest release from the GitHub API, reads the version tag and the first `.apk` asset URL, and compares the version with the one currently written in the HTML. When the versions differ, it rewrites the download URL and version references across the relevant pages, including all locales and the home page, removes the old local build under `storage/`, verifies the result and commits the change as the GitHub Actions bot. The update-files workflow also updates the Buge Files card on the home page.

## Running locally

The site has no build dependency, so it can be opened directly in a browser or served by any static file server. Serving from the repository root is preferred so that relative asset paths resolve correctly. For example:

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Absolute links to https://bugestudio.website and GitHub releases keep pointing to the production services while running locally.

## Deployment

The site is deployed with GitHub Pages from the main branch. The custom domain is configured through the `CNAME` file (bugestudio.website). A push to main publishes the changes. The release workflows also push commits to main, so the repository must allow write access for GitHub Actions. HTTPS should be enforced in the repository's Pages settings.

## Contributing

Issues and pull requests are welcome. Keep changes consistent with the existing markup and stylesheet, and update every language variant that a change affects. Avoid hard-coding values managed by the release workflows, such as APK URLs and version numbers, and keep absolute links on bugestudio.website. When adding a product page, mirror the existing layout and include the page in the softwares listing and, where relevant, in the localized trees.

## Contact

Email: CreepyNightmares@proton.me, buge@bugestudio.website

Telegram: https://t.me/bugestudio

Website: https://bugestudio.website

GitHub: https://github.com/BugeStudioTeam

## Rights

The site content and the Buge Studio name and marks belong to Buge Studio. Product names and third-party trademarks remain the property of their respective owners.
