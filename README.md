<div align="center">
<h1>GymTracker</h1>
<p><strong>Be Your Own Hero</strong></p>
<p>A free workout, nutrition and progress tracker.</p>
<p><a href="https://gymtracker.jalilhadjhabib.com/">Open GymTracker</a> · <a href="https://jalilhadjhabib.com/">Portfolio</a></p>
</div>

## Landing
<p align="center"><img src="assets/screens/landing-desktop.webp" width="88%" alt="Landing page on desktop"></p>
<p align="center">
  <img src="assets/screens/landing-training.webp" width="49%" alt="Training feature section"> <img src="assets/screens/landing-nutrition.webp" width="49%" alt="Nutrition feature section">
</p>
<p align="center">
  <img src="assets/screens/landing-mobile-1.webp" width="30%" alt="Landing page on mobile">
  <img src="assets/screens/landing-mobile-2.webp" width="30%" alt="Program builder section on mobile">
  <img src="assets/screens/landing-mobile-3.webp" width="30%" alt="Feature section on mobile">
</p>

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

<sub>All screenshots show a fictional demo account (Alex Martin) with synthetic data.</sub>

<p align="center"><img src="assets/screens/dashboard-desktop.webp" width="88%" alt="Dashboard with training volume, muscle groups and yearly activity"></p>
<p align="center">
  <img src="assets/screens/training-desktop.webp" width="49%" alt="Training history"> <img src="assets/screens/workout-desktop.webp" width="49%" alt="Workout in progress">
</p>
<p align="center">
  <img src="assets/screens/program-desktop.webp" width="49%" alt="Weekly program"> <img src="assets/screens/daily-log-desktop.webp" width="49%" alt="Daily nutrition log">
</p>
<p align="center">
  <img src="assets/screens/meal-plan-desktop.webp" width="49%" alt="Meal plan"> <img src="assets/screens/foods-desktop.webp" width="49%" alt="Food library">
</p>
<p align="center">
  <img src="assets/screens/weighing-desktop.webp" width="49%" alt="Weight and measurements"> <img src="assets/screens/sleep-desktop.webp" width="49%" alt="Sleep tracking">
</p>
<p align="center"><img src="assets/screens/analytics-desktop.webp" width="88%" alt="Analytics with weight and training volume trends"></p>

### On mobile
<p align="center">
  <img src="assets/screens/dashboard-mobile.webp" width="30%" alt="Mobile dashboard">
  <img src="assets/screens/training-mobile.webp" width="30%" alt="Mobile training">
  <img src="assets/screens/workout-mobile.webp" width="30%" alt="Mobile workout in progress">
  <img src="assets/screens/program-mobile.webp" width="30%" alt="Mobile program">
  <img src="assets/screens/meals-mobile.webp" width="30%" alt="Mobile daily log">
  <img src="assets/screens/meal-plan-mobile.webp" width="30%" alt="Mobile meal plan">
  <img src="assets/screens/weighing-mobile.webp" width="30%" alt="Mobile weight and measurements">
  <img src="assets/screens/sleep-mobile.webp" width="30%" alt="Mobile sleep">
  <img src="assets/screens/analysis-mobile.webp" width="30%" alt="Mobile analytics">
  <img src="assets/screens/login-mobile.webp" width="30%" alt="Mobile login">
  <img src="assets/screens/dashboard-dark-mobile.webp" width="30%" alt="Mobile dark mode dashboard">
  <img src="assets/screens/training-dark-mobile.webp" width="30%" alt="Mobile dark mode training">
</p>

### French, Arabic and dark mode
<p align="center">
  <img src="assets/screens/dashboard-fr-desktop.webp" width="49%" alt="Dashboard in French"> <img src="assets/screens/daily-log-fr-desktop.webp" width="49%" alt="Daily log in French">
</p>
<p align="center"><img src="assets/screens/dashboard-ar-desktop.webp" width="88%" alt="Arabic interface with right-to-left layout"></p>
<p align="center">
  <img src="assets/screens/weighing-dark-desktop.webp" width="49%" alt="Dark mode weight tracking"> <img src="assets/screens/dashboard-dark-desktop.webp" width="49%" alt="Dark mode dashboard">
</p>
<p align="center">
  <img src="assets/screens/dashboard-fr-mobile.webp" width="30%" alt="French dashboard on mobile">
  <img src="assets/screens/daily-log-fr-mobile.webp" width="30%" alt="French daily log on mobile">
  <img src="assets/screens/dashboard-ar-mobile.webp" width="30%" alt="Arabic dashboard on mobile, right-to-left">
  <img src="assets/screens/training-ar-mobile.webp" width="30%" alt="Arabic training on mobile, right-to-left">
</p>

## Architecture

A Next.js, React and TypeScript frontend is served from a VPS, separately from the API. Cloudflare Workers handle API requests and Cloudflare D1 stores account and tracking data. Recharts renders progress visualizations.

React · TypeScript · Next.js · Tailwind CSS · shadcn/ui · Recharts · Cloudflare Workers · D1 · Nginx

This repository presents the product. The application source is maintained in a private repository.

## My role

I develop and maintain the product across training and nutrition workflows, the backend API, data storage, localization and deployment.

## Created by

[Jalil Hadj Habib](https://github.com/jalilhadjhabib) · [Portfolio](https://jalilhadjhabib.com/)
