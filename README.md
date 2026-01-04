# Voltaris Solar

Voltaris Solar is a modular solar monitoring and management platform built as three services: a React-based frontend, a TypeScript backend API, and a dedicated data/analytics API for ingesting and exposing solar metrics.

## Repositories

- **Frontend (React + Vite)** – User-facing web application for visualizing solar production, consumption, and system status.   
  `Voltaris-Solar-frontend`  
  https://github.com/Mohamed-Salman-Afhan/Voltaris-Solar-frontend

- **Backend API (TypeScript)** – Core API handling authentication, domain logic, and integration with underlying data services.[2]
  `Voltaris-Solar-backend`  
  https://github.com/Mohamed-Salman-Afhan/Voltaris-Solar-backend

- **Data API (TypeScript)** – Data/AI layer responsible for ingesting, processing, and serving solar data for analytics and dashboards.   
  `Voltaris-Solar-data-api`  
  https://github.com/Mohamed-Salman-Afhan/Voltaris-Solar-data-api

## Tech Stack

- **Frontend:** React, Vite, JavaScript/TypeScript, modern SPA tooling.   
- **Backend & Data APIs:** Node.js, TypeScript, Nodemon-based dev setup. 

## High-Level Architecture

- The **frontend** consumes both the backend and data APIs to render dashboards, charts, and management views.   
- The **backend** exposes REST endpoints for core platform features such as user and system operations.
- The **data API** focuses on metrics, telemetry, and analytics-related endpoints to power insights and monitoring features. 

## Getting Started

Each service is versioned and deployed independently. 

1. Clone the relevant repository (frontend, backend, or data API).   
2. Install dependencies with your preferred package manager (`npm install` or equivalent).   
3. Start the development server using the scripts provided in each repo’s `package.json`.   

Refer to the individual READMEs in each repository (or create them) for environment variables, available scripts, and API details.
