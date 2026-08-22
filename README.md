# DCDS — Air Quality and Environmental Data Collection System

DCDS (Data Collection and Environmental Data System) is a full-stack web application designed to collect, manage, analyze, and visualize environmental data across different cities.

The system combines a Flask-based backend, MySQL database, interactive dashboards, and the OpenWeatherMap API to provide environmental monitoring and analysis capabilities.

---

## 📌 Overview

Environmental data is often distributed across multiple sources, making it difficult to monitor air quality and understand its relationship with other urban factors.

DCDS provides a centralized platform for managing environmental information such as:

- Air Quality Index (AQI)
- Air pollutants
- Weather conditions
- Vehicle information
- Emissions
- Population
- Public transportation
- Energy sources
- Waste management
- Environmental health impacts

The collected data is presented through interactive dashboards and analytical views to make environmental information easier to understand and compare across cities.

---

## ✨ Features

### 📊 Environmental Dashboard

The dashboard provides an overview of environmental conditions and key statistics, including:

- Average AQI by city
- AQI trends
- Vehicle distribution
- Environmental health impacts
- Emissions data
- City-level environmental statistics

### 🌍 City-Based Analysis

Environmental information can be viewed and compared across different cities.

The system supports:

- City filtering
- AQI sorting
- Health-impact sorting
- Configurable result limits
- City-level environmental analysis

### 🌤️ Live Weather & Pollution Data

The application integrates with the **OpenWeatherMap API** to retrieve live environmental information.

The API integration provides:

- Temperature
- Humidity
- Wind speed
- Precipitation
- Air Quality Index
- PM2.5
- PM10
- NO₂
- SO₂
- CO
- O₃

### 🏥 Health Impact Analysis

The system associates environmental data with recorded health-impact information, including:

- Respiratory cases
- Lung cancer cases
- Asthma cases
- Total cases

This allows environmental conditions to be analyzed alongside related health indicators.

### 🚗 Environmental Analytics

The analytics section provides information related to:

- Vehicle distribution
- Emissions
- Population
- Public transportation
- Sources of energy
- Waste management

### 🔐 Authentication & Role-Based Access

The application includes user authentication and role-based access control.

Administrative functionality is protected through dedicated authorization checks.

### 📝 Audit Logging

Important user actions can be recorded through an audit-log system, providing a history of operations performed within the application.

### 📥 CSV Data Export

Selected datasets can be exported as CSV files for further analysis or external use.

Supported exports include data related to:

- Cities
- Monitoring stations
- AQI
- Vehicles
- Emissions

---

## 🏗️ System Architecture

The application follows a three-tier architecture:

```text
┌───────────────────────────────┐
│          Frontend             │
│ HTML • CSS • Bootstrap        │
│ JavaScript • Chart.js         │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│        Flask Backend          │
│ Python • Flask • Jinja2       │
│ REST/API Routes • Auth        │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│        MySQL Database         │
│ Environmental & User Data     │
└───────────────────────────────┘
                │
                ▼
       OpenWeatherMap API
       Live Weather & AQI Data
