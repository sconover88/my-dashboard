# My Dashboard

A single-page analytics dashboard for FastForward Logistics Company, displaying monthly business metrics for 2025. Built with Vue 3, TypeScript, Vuetify 3, and Chart.js.

## Features

- **Summary cards** — Revenue, visitors, conversions, and orders with month-over-month change indicators
- **Charts** — Bar chart for revenue, line chart for visitors, area chart for conversions trend, plus shipment volume, on-time delivery rate, and open exceptions charts
- **Regional performance** — US map visualization of shipment counts by region
- **Month picker** — Filter all cards and charts to a specific month, or view the full year with "All"
- **Dark theme** — Clean, minimal Vuetify dark theme
- **Responsive** — Cards and charts stack on smaller screens

## Tech Stack

- [Vue 3](https://vuejs.org/) with `<script setup>` and TypeScript
- [Vuetify 3](https://vuetifyjs.com/) for UI components and layout
- [Chart.js](https://www.chartjs.org/) via [vue-chartjs](https://vue-chartjs.org/) for all charts
- [Vite](https://vite.dev/) for development and builds

## Getting Started

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Project Structure

```
src/
  views/HomeView.vue      # Main dashboard view
  components/MetricCard.vue  # Summary metric card component
  data/metrics.json       # Fake dataset (Jan–Dec 2025)
  plugins/vuetify.ts      # Vuetify configuration
  router/index.ts         # Vue Router setup
```

## Data

All data is loaded from a local JSON file (`src/data/metrics.json`) — no API calls. Each month includes revenue, visitors, conversions, orders, shipment volume, on-time delivery rate, regional performance, and open exceptions.
