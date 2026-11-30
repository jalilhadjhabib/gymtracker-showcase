<div align="center">
<h1>GymTracker</h1>
<p><strong>Be Your Own Hero</strong></p>
<p>A free workout, nutrition and progress tracker.</p>
<p><a href="https://gymtracker.jalilhadjhabib.com/">Open GymTracker</a> · <a href="https://jalilhadjhabib.com/">Portfolio</a></p>
</div>

![GymTracker landing page](assets/landing.jpg)

![Landing in dark mode](assets/landing-dark.jpg)

## What it does

GymTracker helps people plan workouts, log training and follow their progress alongside nutrition and recovery habits.

- Workout programs and exercise catalogue
- Set, repetition and weight logging
- Meals, hydration, sleep and body weight tracking
- Training volume and progress charts
- English, French and Arabic, with right-to-left layout for Arabic
- Light and dark modes
- Responsive interface and installable PWA
- Free public registration and email verification

## Inside the app

The screenshots show a fictional demo account using synthetic data.

![Desktop training dashboard](assets/desktop-dashboard.jpg)

| Mobile dashboard | Mobile workout |
| --- | --- |
| ![Mobile dashboard](assets/mobile-dashboard.jpg) | ![Mobile workout](assets/mobile-workout.jpg) |

### Arabic and RTL

![Arabic interface](assets/arabic-rtl.jpg)

## Architecture

A Next.js, React and TypeScript frontend is served from a VPS, separately from the API. Cloudflare Workers handle API requests and Cloudflare D1 stores account and tracking data. Recharts renders progress visualizations.

React · TypeScript · Next.js · Tailwind CSS · shadcn/ui · Recharts · Cloudflare Workers · D1 · Nginx

This repository presents the product. The application source is maintained in a private repository.

## My role

I develop and maintain the product across training and nutrition workflows, the backend API, data storage, localization and deployment.

## Created by

[Jalil Hadj Habib](https://github.com/jalilhadjhabib) · [Portfolio](https://jalilhadjhabib.com/)
