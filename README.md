# AeroVision-S Dashboard

An intelligent hybrid energy node monitoring dashboard that continuously compares external environmental energy (solar irradiance and wind availability) with internal energy production and consumption.

![AeroVision-S Prototype](/images/aerovision-prototype.png)

## Overview

AeroVision-S is a smart renewable micro-energy system that uses embedded AI to:

- **Predict Power Generation** - Real-time forecasting of solar and wind energy output
- **Monitor Consumption** - Track energy usage and optimize distribution
- **Detect Anomalies** - Identify issues like shading, overheating, vibration faults, or wind irregularities
- **Auto-Correct Problems** - Analyze causes and provide optimal corrective solutions

## Features

### Core Dashboard
- **Energy Overview** - Real-time metrics for solar/wind generation, consumption, battery level, and grid export
- **System Visualization** - Interactive 3D view with panel angle controls and turbine RPM monitoring
- **Environmental Data** - Live temperature, humidity, pressure, solar irradiance, and wind speed

### Energy Management
- **Energy Flow** - Multi-tab visualization with generation trends and battery state charts
- **Solar System** - Detailed panel monitoring, MPPT tracking, and cell-level diagnostics
- **Wind System** - Turbine RPM, pitch control, yaw direction, and power curve analysis
- **Storage** - Battery health, charge cycles, temperature, and charge/discharge scheduling

### AI & Analytics
- **AI Insights** - Neural engine analysis with optimization suggestions and efficiency milestones
- **Power Prediction** - ML-based forecasting with confidence scores and safe consumption limits
- **Anomaly Detection** - Real-time monitoring with automatic AI-generated solutions
- **Performance** - Efficiency gauges, component health, and benchmarking

### Operations
- **Weather Forecast** - 7-day forecast with energy potential indicators
- **Maintenance** - Component health tracking, task management, and predictive maintenance
- **Savings** - Financial tracking, CO2 offset calculator, and ROI analysis
- **Reports** - Automated report generation with scheduling and export options
- **Settings** - Complete configuration for display, notifications, thresholds, and system settings

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **UI Components**: shadcn/ui
- **Styling**: Tailwind CSS v4
- **Charts**: Recharts
- **Icons**: Lucide React
- **Language**: TypeScript

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
\`\`\`bash
git clone https://github.com/yourusername/aerovision-s-dashboard.git
cd aerovision-s-dashboard
\`\`\`

2. Install dependencies:
\`\`\`bash
npm install
# or
yarn install
\`\`\`

3. Run the development server:
\`\`\`bash
npm run dev
# or
yarn dev
\`\`\`

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

\`\`\`
├── app/
│   ├── globals.css          # Global styles and design tokens
│   ├── layout.tsx           # Root layout with fonts
│   └── page.tsx             # Main entry point
├── components/
│   ├── views/               # Page views for each sidebar item
│   │   ├── dashboard-view.tsx
│   │   ├── energy-flow-view.tsx
│   │   ├── solar-system-view.tsx
│   │   ├── wind-system-view.tsx
│   │   ├── storage-view.tsx
│   │   ├── ai-insights-view.tsx
│   │   ├── anomalies-view.tsx
│   │   ├── analytics-view.tsx
│   │   ├── performance-view.tsx
│   │   ├── weather-view.tsx
│   │   ├── maintenance-view.tsx
│   │   ├── savings-view.tsx
│   │   ├── reports-view.tsx
│   │   └── settings-view.tsx
│   ├── dashboard.tsx        # Main dashboard container
│   ├── sidebar.tsx          # Navigation sidebar
│   ├── header.tsx           # Top header bar
│   ├── energy-overview.tsx  # Energy metrics cards
│   ├── environmental-data.tsx
│   ├── system-visualization.tsx
│   ├── energy-flow-chart.tsx
│   ├── power-prediction.tsx
│   ├── anomaly-detection.tsx
│   ├── ai-insights.tsx
│   ├── system-controls.tsx
│   ├── weather-forecast.tsx
│   ├── maintenance-schedule.tsx
│   ├── energy-savings.tsx
│   └── alerts-panel.tsx
└── public/
    └── images/
        └── aerovision-prototype.png
\`\`\`

## Color Scheme

| Token | Usage |
|-------|-------|
| `--primary` | Cyan (#06b6d4) - Primary actions, wind indicators |
| `--secondary` | Amber (#f59e0b) - Solar indicators, warnings |
| `--background` | Dark slate (#0f172a) - Main background |
| `--card` | Slate (#1e293b) - Card backgrounds |
| `--accent` | Emerald - Success states, positive trends |
| `--destructive` | Red - Errors, critical alerts |

## Future Enhancements

- [ ] Energy Trading Module - Peer-to-peer grid energy trading
- [ ] Multi-Node Network - Monitor multiple AeroVision-S units
- [ ] Load Scheduling - AI-optimized appliance scheduling
- [ ] Mobile App - Push notifications and remote control
- [ ] API Integration - Connect to real hardware sensors
- [ ] Machine Learning Models - Enhanced prediction accuracy




**AeroVision-S** - Maximizing efficiency, reliability, and autonomous operation of renewable micro-energy systems.
