# Tracking-Simulation-App
A Python-based application that simulates tracking device locations using mock data. Designed to demonstrate data processing, visualization, and pattern detection.

## Overview 
This app generates mock GPS traces for multiple devices, processes movement data, detects patterns like stops and loops, and visualizesthe results.

## Project Structure
-'tracking_simulation/'
-'data_generator.py': creates mock GPS and altitude traces.
-'processor.py': computes distances, speed, cumulative travel, and smoothing.
-'pattern_detector.py': identifies stop events, speed anomalies, and loop-like behavior.
