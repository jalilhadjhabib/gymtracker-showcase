# GymTracker

GymTracker helps people plan workouts, log training and follow their progress alongside nutrition and recovery habits.

[Open GymTracker](https://gymtracker.jalilhadjhabib.com/)

## What it does

- Build a training plan and log sessions, sets and repetitions.
- Track meals, hydration and sleep.
- Review training volume and progress over time.
- Use the app in English, French or Arabic, with right-to-left layout for Arabic.

## Architecture

A Next.js, React and TypeScript frontend is served separately from the API. Cloudflare Workers handle API requests and Cloudflare D1 stores account and tracking data. Recharts renders progress visualizations in the frontend.

## My role

I develop and maintain the product across training and nutrition workflows, the backend API, data storage, localization and deployment.

## Demo

The public landing page links to free signup. The screenshots show a fictional demo account using synthetic data.

![Desktop training dashboard](assets/desktop-dashboard.jpg)

| Mobile dashboard | Mobile workout |
| --- | --- |
| ![Mobile dashboard](assets/mobile-dashboard.jpg) | ![Mobile workout](assets/mobile-workout.jpg) |
