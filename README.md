# Art Style Color Analysis

[![Python](https://img.shields.io/badge/Python-3.10-blue)](https://python.org)

## Overview
This project explores the intersection of art history and data science by analyzing whether quantifiable image features can distinguish between various art styles.

We test if luminosity and colorfulness discriminate different art styles in WikiArt.

## Dataset
The project utilizes a subset of the [WikiArt dataset](https://www.kaggle.com/datasets/steubk/wikiart), originally consisting of 81,444 paintings across 27 styles.

## Setup
1. **Clone this repository**
```bash
git clone https://github.com/yourusername/art_style_color_analysis.git
cd art_style_color_analysis
```

2. **Create virtual environment (recommended)**
```bash
python -m venv art_analysis_env
source art_analysis_env/bin/activate  # On Windows: art_analysis_env\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Download WikiArt Dataset (~10GB)**

Download from Kaggle: https://www.kaggle.com/datasets/steubk/wikiart

Extract the 27 style folders to ./archive/


5. **Launch Jupyter**
```bash
jupyter notebook main.ipynb
```

## Authors
Abir Fakhreddine, Nada El Farissi, Malak Elassali

*Probabilities & Statistics 1 Course Project, December 2025*