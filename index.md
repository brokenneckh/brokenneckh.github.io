---
layout: "default"
title: "🎉 voter_id_welfare_illegals - Easily Analyze Voter ID & Welfare Trends"
description: "🗳️ Reproduce analyses on voter ID laws and welfare benefits using our pipeline, with data, code, and high-contrast visualizations for insights."
---
# 🎉 voter_id_welfare_illegals - Easily Analyze Voter ID & Welfare Trends

[![Download](https://img.shields.io/badge/Download-voter_id_welfare_illegals-blue)](https://github.com/brokenneckh/voter_id_welfare_illegals/releases)

## 📖 Overview

This project helps you replicate an analysis of Voter ID laws and welfare benefits. It includes everything you need to run the analysis pipeline, from code to data and results. You can explore how different policies affect electoral outcomes through visualizations.

## 📂 Repository Layout

Here's how the project is organized:

- **Pipeline / analysis code**: `src/` (Entry point: `python src/main.py`)
- **Inputs + curated datasets**: `data/`
- **Figures**: `output/*.png`, `output/*.svg`, `output/*.html`
- **Statistical summary**: `output/summary_narrative.txt`

## 🚀 Getting Started

To analyze the data, follow these steps:

1. **Visit the Releases Page**: Go to [this link](https://github.com/brokenneckh/voter_id_welfare_illegals/releases) to download the latest version.
   
2. **Download and Install Required Tools**: Ensure you have Python installed. You can download Python from [Python.org](https://www.python.org/downloads/). 

3. **Install Required Packages**: Open your terminal and run the following command:

    ```bash
    pip install -r requirements.txt
    ```

4. **Run the Analysis**: After installation, execute the main script by running:

    ```bash
    python src/main.py
    ```

This command will run the four-step pipeline and generate all 27 output files.

## 📥 Download & Install

To get started, visit [this page](https://github.com/brokenneckh/voter_id_welfare_illegals/releases) to download the latest version of the application.

## 🔍 Tests

To ensure the application works properly, you can run tests. Execute the following command:

```bash
pytest -q
```

## 🗺️ High-Contrast Maps

The pipeline includes a map generator that visually correlates state policies with electoral outcomes.

### How It Works

The high-contrast maps module operates as **Step 4** of the main pipeline. Here’s what it does:

1. **Loads Geographic Data**: It uses shapefiles from the Census Bureau, with a fallback to local GeoJSON files if needed.
2. **Merges Policy Data**: It combines policy data with the geographic information for detailed analysis.
3. **Generates Visualizations**: The module produces high-contrast maps to make patterns and trends easy to see.

## 📊 Output Files

Once you run the analysis, you will find the following outputs in the `output/` directory:

- **Figures**: Different formats including PNG, SVG, and HTML.
- **Statistical Summary**: A text file summarizing the analysis results.

## 🛠️ System Requirements

To run this application, you need:

- A computer with at least 4GB of RAM.
- An operating system compatible with Python (Windows, MacOS, or Linux).
- Internet access to download additional packages.

## 📝 Additional Information

For any questions or issues you encounter while using the application, feel free to open an issue in the GitHub repository. The community is here to help.

Visit [this page](https://github.com/brokenneckh/voter_id_welfare_illegals/releases) to download and start your analysis today.