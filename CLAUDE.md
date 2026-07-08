# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Static single-page portfolio website for DJ–Uro, a Croatian DJ. All HTML, CSS, and JavaScript live in a single file (`index.html`). Video assets are in `snimke/`. No build tools, package manager, or dependencies — open `index.html` directly in a browser to preview.

## Architecture

Everything is in `index.html`:
- **CSS**: inline `<style>` block; uses CSS custom properties defined in `:root` (`--black`, `--white`, `--gray`, `--light`, `--border`, `--accent`)
- **HTML**: sections in order — nav, hero, about, genres, mixes, events, contact, gallery, video CTA, footer
- **JS**: two inline `<script>` functions — scroll shadow on navbar (`scrolled` class toggle) and `handleSubmit` for the contact form (client-side only; no backend)

## Key details

- **Language**: Croatian (`lang="hr"`)
- **Videos**: referenced from `snimke/` with `.mov` and `.MP4` extensions; all use `autoplay muted loop playsinline`
- **Contact form**: `handleSubmit` simulates submission with a 3-second button state change — there is no actual form backend or email service wired up
- **Responsive breakpoints**: `@media (max-width: 900px)` and `@media (max-width: 600px)`
- **Instagram**: `https://www.instagram.com/dj_ur0/` — used in events "Saznaj više" links, contact section, footer, and video CTA
