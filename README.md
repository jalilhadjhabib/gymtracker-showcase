<div align="center">
<h1>GymTracker</h1>
<p><strong>Be Your Own Hero</strong></p>
<p>A free workout, nutrition and progress tracker.</p>
<p><a href="https://gymtracker.jalilhadjhabib.com/">Open GymTracker</a> · <a href="https://jalilhadjhabib.com/">Portfolio</a></p>
</div>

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

## Screenshots

<p align="center"><img src="assets/screens/gym-landing-desktop.webp" width="88%" alt="Landing page on desktop"></p>
<p align="center"><img src="assets/screens/gym-dashboard-desktop.webp" width="88%" alt="Dashboard with training volume, muscle groups and yearly activity"></p>
<p align="center"><img src="assets/screens/gym-workout-desktop.webp" width="88%" alt="Workout in progress"></p>
<p align="center"><img src="assets/screens/gym-weighing-dark-desktop.webp" width="88%" alt="Dark mode weight tracking"></p>
<p align="center">
  <img src="assets/screens/gym-dashboard-mobile.webp" width="30%" alt="Mobile dashboard">
  <img src="assets/screens/gym-workout-mobile.webp" width="30%" alt="Mobile workout in progress">
  <img src="assets/screens/gym-meal-plan-mobile.webp" width="30%" alt="Mobile meal plan">
</p>
<p align="center">
  <img src="assets/screens/gym-dashboard-dark-mobile.webp" width="30%" alt="Mobile dark mode dashboard">
  <img src="assets/screens/gym-dashboard-ar-mobile.webp" width="30%" alt="Arabic dashboard on mobile, right-to-left">
  <img src="assets/screens/gym-sleep-mobile.webp" width="30%" alt="Mobile sleep">
</p>

<sub>All screenshots show a fictional demo account (Alex Martin) with synthetic data.</sub>

## Architecture

A Next.js, React and TypeScript frontend is served from a VPS, separately from the API. Cloudflare Workers handle API requests and Cloudflare D1 stores account and tracking data. Recharts renders progress visualizations.

React · TypeScript · Next.js · Tailwind CSS · shadcn/ui · Recharts · Cloudflare Workers · D1 · Nginx

This repository presents the product. The application source is maintained in a private repository.

## My role

I develop and maintain the product across training and nutrition workflows, the backend API, data storage, localization and deployment.

## Created by

[Jalil Hadj Habib](https://github.com/jalilhadjhabib) · [Portfolio](https://jalilhadjhabib.com/)
