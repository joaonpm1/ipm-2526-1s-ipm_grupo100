[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/RRR0dMh0)
[![Open in Codespaces](https://classroom.github.com/assets/launch-codespace-2972f46106e565e64193e422d61a12cf1da4916b45550586e14ef0a7c637dd04.svg)](https://classroom.github.com/open-in-codespaces?assignment_repo_id=21028242)

# group-template

Template do Repositório de Grupo

- Aluno1: Pedro Miguel de Abreu Argainha | A104351 | PedroArgainha
- Aluno2: João Nuno Pereira Machado | A104084 | joaonpm1
- Aluno3: Filipe Teixeira Viana | A104361 | ftviana

Figma Link: https://www.figma.com/design/iW7tuc2ury2NIoddpngJdd/Prot%C3%B3tipo?node-id=0-1&t=MPw9iuRX6PGhHKfA-1

# InsideView - Airbnb Data Analytics Dashboard

A Vue.js application for exploring and analyzing Airbnb listing data across Porto, Lisbon, and Barcelona. Built with Vue 3, Vite, and Leaflet maps.

## Features

- **Explore Data**: Interactive heatmaps and trend charts for Airbnb listings
- **Compare Cities**: Side-by-side comparison of metrics across cities and time periods
- **Anomalies Detection**: Identify suspicious listings (multi-host, high occupancy, price spikes, etc.)
- **Export Reports**: Generate PDF reports with filtered data
- **Multi-currency Support**: View prices in EUR, USD, or GBP
- **Historical Data**: Analyze data across multiple time periods (Mar/Jun/Sep 2025)

## Prerequisites

- **Node.js** v20.19.0+ or v22.12.0+
- **npm** (comes with Node.js)

## Installation

1. Clone the repository:

```sh
git clone <repository-url>
```

2. Install dependencies:

```sh
npm install
```

3. Build the database from CSV files:

```sh
python build_jsondb.py db
```

## Running the Application

You need to run **both** the backend server and the frontend dev server:

### 1. Start the JSON Server (Backend API)

```sh
npm run server
```

This starts the API server at `http://localhost:3000`

### 2. Start the Vue Development Server (Frontend)

In a new terminal:

```sh
npm run dev
```

This starts the app at `http://localhost:5173`

## Build for Production

```sh
npm run build
```

The built files will be in the `dist/` folder.

## Tech Stack

### Frontend

- **Vue 3** (^3.5.22) - Frontend framework
- **Vite** (^7.1.7) - Build tool
- **Vue Router** (^4.6.3) - Client-side routing

### Maps & Geospatial

- **Leaflet** (^1.9.4) - Interactive maps
- **@vue-leaflet/vue-leaflet** (^0.10.1) - Vue 3 Leaflet components
- **leaflet.heat** (^0.2.0) - Heatmap layer for Leaflet
- **@fawmi/vue-google-maps** (^0.9.79) - Google Maps integration

### Data Visualization

- **Chart.js** (^4.5.1) - Charts and graphs
- **vue-chartjs** (^5.3.3) - Vue 3 wrapper for Chart.js

### PDF Export

- **jsPDF** (^2.5.1) - PDF generation
- **jspdf-autotable** (^3.8.3) - Table plugin for jsPDF

### Backend

- **JSON Server** (^1.0.0-beta.3) - Mock REST API

## Project Structure

```
src/
├── components/     # Reusable components (HeatmapMap, TrendChart, etc.)
├── views/          # Page components (Home, ExploreData, Compare, etc.)
├── layouts/        # Layout wrappers
├── router/         # Route definitions
├── store.js        # Global state (currency, period)
└── main.js         # App entry point

db/                 # Source CSV data files
├── porto/
├── lisbon/
└── barcelona/
```

## Data Source

Listing data sourced from [Inside Airbnb](http://insideairbnb.com/).
