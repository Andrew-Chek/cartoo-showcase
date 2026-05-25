# Cartoo

<p align="center">
  <img src="logo_image.jpg" width="120" alt="Cartoo logo"/>
</p>

<p align="center">
  A React Native mobile app for smart shopping lists with real-time price comparison across local retailers and geolocation-based store discovery.
</p>

---

> **Note:** This repository contains documentation and screenshots only. The source code is private.

---

## What is Cartoo?

Cartoo helps you shop smarter. You build a shopping list, the app finds nearby stores and shows you where each item is cheapest, and lets you submit prices directly from the store using your camera.

Prices are crowdsourced — every user who submits a price makes the app more useful for everyone else. An AI verification step (Claude Vision API) reads price tags from photos to reduce manual input and filter out incorrect submissions.

This project is a natural evolution of [ShopTrack](https://github.com/Andrew-Chek/shoptrack-fe), a full-stack shopping app built during my diploma, rebuilt from scratch as a native mobile app with a better architecture and real geolocation support.

---

## Screenshots

<table>
  <tr>
    <td align="center"><b>Shopping List</b></td>
    <td align="center"><b>Price View</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/list-page.jpg" width="280"/></td>
    <td><img src="screenshots/prices.jpg" width="280"/></td>
  </tr>
  <tr>
    <td align="center"><b>Store Map</b></td>
    <td align="center"><b>Store Selection</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/shop_location.jpg" width="280"/></td>
    <td><img src="screenshots/location.jpg" width="280"/></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>GPS Location</b></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="screenshots/gps_popup.jpg" width="280"/></td>
  </tr>
</table>

---

## Features

**Currently implemented (MVP in progress)**
- Multiple shopping lists with item management
- Store discovery on an interactive map (Google Maps)
- GPS location or manual location selection
- Price tracking per item per store with freshness indicators
- Price comparison view — estimated total across your saved stores
- Store chain selection (Carrefour, Monoprix, Lidl, Intermarché, etc.)

**In development**
- Photo-based price submission with AI verification (Claude Vision API)
- Shared price database via backend (Supabase)
- Price verification — prices confirmed by multiple users get marked as verified
- Geolocation-triggered reminders when near a store with items on your list

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile framework | React Native (Expo) |
| Language | TypeScript |
| Maps | React Native Maps (Google Maps / Apple Maps) |
| Location | Expo Location |
| Local storage | AsyncStorage |
| Backend (planned) | Supabase (Postgres + Auth + Storage) |
| AI verification (planned) | Claude Vision API (Anthropic) |

---

## Project Background

ShopTrack (my diploma project) was a full-stack Angular + ASP.NET Core app for price tracking. After finishing it, I wanted to rebuild the concept properly as a native mobile app — better UX, real geolocation, and a crowdsourced price model that improves with use.

Cartoo is that rebuild. Built solo, outside of work hours, as a hands-on way to learn React Native and mobile architecture while solving a problem I actually have.