# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Listeners exploring music and saving favourite songs.

## Product Purpose

BunnyBeats is a music discovery website where listeners browse music, play previews, and save favourites and songs to a personal library.

## Capabilities and Constraints

The current project is a static HTML, Tailwind CSS, and vanilla JavaScript website. Music browsing, demo playback, search, favourites, and library features run in the browser. No authentication or password recovery backend is configured; the interface must not claim to authenticate users, create accounts, or send reset messages.

## Brand Commitments

The product is BunnyBeats, with a dark purple music identity accented by neon pink and purple. Preserve the existing BunnyBeats logo and supplied artwork. The authentication experience follows the existing site's theme switcher and pink-purple palette.

## Evidence on Hand

- Existing music site and front-end interactions in `js/main.js`.
- Existing page and theme styles in `css/tailwind.css`.
- BunnyBeats logo at `assets/images/bunnybeats-logo.png` and home banner at `assets/images/bunnybeats-home-banner.png`.
- No authentication service, API credentials, or backend are present in the project.

## Product Principles

- Make it easy to discover music and save favourites.
- Preserve familiar navigation and the BunnyBeats identity across pages.
- Be clear about what works in the browser and what requires a connected service.
- Never store or expose users' passwords in the frontend.
