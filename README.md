# Bullet Project (Event Ticketing UI)

A React web app for browsing events and adding tickets to a cart, using the etkinlik.io events API.

## Overview
The app lists current events, categories and venues fetched from the etkinlik.io API, shows event details with an embedded map, and lets users add tickets to a shopping cart. Past events are listed separately. Ticket prices are generated randomly in the UI because the API provides none, and there is no real payment or backend. Built as a team project.

## Features
- Home page with event slider and listing
- Category list and per-category event pages
- Event detail page: poster, description, venue, dates, embedded Google map, call and directions buttons
- Venue page listing all events at that venue
- Time-based event view and a page for past events
- Shopping cart sidebar with quantities and total (client-side state only)

## Tech stack
React 18, React Router 6, axios, Material UI, Bootstrap 5, Splide / react-slick, moment, Create React App.

## Getting started
```bash
npm install
cp .env.example .env
npm start
```
Fill in `.env`, then open http://localhost:3000. The `.env` file is git-ignored.

Environment variables:
- `REACT_APP_ETKINLIK_API_KEY` - your etkinlik.io API key (sent as the `X-Etkinlik-Token` header)
- `REACT_APP_GOOGLE_MAPS_API_KEY` - Google Maps Embed API key, used for the fallback address map

## Project structure
- `src/pages/` - home, categories, category, past tickets, event details
- `src/components/` - navigation, sliders, search, cart sidebar, API service (`services/api.jsx`)
- `src/ticketManagment.js` - cart and data context providers
- `src/assets/` - CSS, fonts, images

## Notes
This is an early project from 2023 kept for reference. It depends on the external etkinlik.io API.
