# Tracking-Simulation-App
A Python-based application that simulates tracking device locations using mock data. Designed to demonstrate data processing, visualization, and pattern detection.

## Overview 
This app generates mock GPS traces for multiple devices, processes movement data, detects patterns like stops and loops, and visualizesthe results.

## Project Structure
-'tracking_simulation/'
-'data_generator.py': creates mock GPS and altitude traces.
-'processor.py': computes distances, speed, cumulative travel, and smoothing.
-'pattern_detector.py': identifies stop events, speed anomalies, and loop-like behavior.
-'visualizer.py': renders track and speed visualization.
-'main.py': CLI entrypoint to run the simulation.
-'app.py': quick script entrypoint to run with plots.
-'requirements.txt': Python dependencies.

## Setup
1. Create a virtual environment:
   '''bash
   python3 -m venv .venv
   source .venv/bin/activate
   '''
2. Install dependencies:
   '''bash
   pip install -rrequirements.txt
   '''

## Usage
Run the demo with visualization:
'''bash
python app.py
'''

Run using the package CLI:
'''bash
python -m tracking_simulation.main --devices 3 --points 200 --show-plots
'''

## What it demonstrates
-Mock device path generation with timestamped coordinates
-Distance and speed computation from GPS traces
-Stop detection and anomaly identification
-Multi-device route visualization and speed profiling

## Notes
-The mock data is synthetic and buiilt from parametric curved paths.
-Visual output uses 'matplotlib' to show tracks, stops, and speed trends.


