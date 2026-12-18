# AGROPIXEL — Hyperlocal Climate Intelligence

A responsive React/Vite hackathon prototype for SIH problem statement SIH26074.

## Included in this prototype
- Overview dashboard and panchayat-wise sample weather cards
- Interactive illustrative microgrid map with selectable panchayat markers
- Forecast studio with rainfall chart and weather variables
- Risk monitor with illustrative risk flags
- Crop advisory interface
- What-if agricultural activity simulator
- Community observation submission form
- Model lab with baseline-vs-downscaled demo chart and validation checklist
- Responsive desktop/mobile layout

## Important data and model disclaimer
This package is a **frontend prototype**. Weather values, map geometry, confidence scores, risk labels, community reports and model evaluation metrics are illustrative sample data. They are not live IMD forecasts, actual observations, calibrated model outputs or operational agricultural advice. Do not present the demo metrics as measured model improvement.

The map is a stylized illustrative pilot view, not official panchayat boundaries. Connect authoritative administrative boundary data before using it geographically.

## Requirements
- Node.js 18+ (Node 20 LTS recommended)
- npm

## Run on Windows Command Prompt
1. Extract the ZIP.
2. Open Command Prompt in the extracted `agropixel` folder.
3. Run:

```cmd
npm.cmd install
npm.cmd run dev
```

4. Open the local URL printed in Command Prompt (usually http://localhost:5173).

To create a production build:

```cmd
npm.cmd run build
```

The build output will be in `dist`.

## Suggested next integration steps
1. Choose one pilot district and obtain official Gram Panchayat boundary polygons.
2. Obtain permitted IMD forecast and historical observation datasets, plus terrain/elevation and land-cover data.
3. Build a Python preprocessing pipeline to align all sources to a common grid and forecast timestamp.
4. Train a baseline (block forecast copied directly) and an ML downscaling model; use time-based held-out validation.
5. Calculate MAE, RMSE, bias and event-detection metrics from real observations.
6. Add a FastAPI backend and replace the demo arrays in `src/main.jsx` with API responses.
7. Have agricultural domain experts validate crop-stage advisory rules before operational use.

## Project structure
```text
agropixel/
  index.html
  package.json
  src/
    main.jsx
    styles.css
```
