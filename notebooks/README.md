# Sentinel-1 / Sentinel-2 temporal fingerprints (Netherlands)

This repository contains **validated, working notebooks** for extracting
point-based temporal fingerprints from Sentinel-1 GRD and Sentinel-2 L2A data
using CREODIAS and SNAP.

## What is production-ready
- Sentinel-1 GRD discovery, filtering, preprocessing, and point sampling
- Sentinel-2 L2A point + neighborhood sampling
- SNAP-based processing with local SAFE caching

## What is NOT included
- Raw Sentinel data (CREODIAS /eodata)
- Derived rasters and samples
- SNAP installation
- Conda environments

## Local assumptions
The notebooks assume the following local directories exist:
- ~/data/          (input data, caches, samples)
- SNAP installed locally (esa-snap)

These paths can be adapted if needed.

## Entry points
- notebooks/s1/*FINAL*.ipynb
- notebooks/s2/*FINAL*.ipynb
