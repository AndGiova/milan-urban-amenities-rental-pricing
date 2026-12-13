# Urban Amenities and Short-Term Rental Pricing in Milan: A Spatial Data Science Analysis

**Author:** Andrea Giovanelli (Politecnico di Milano)

## Overview
This repository contains the code and datasets for a spatial data science analysis investigating how urban accessibility (public transit, green areas, and commercial amenities) affects short-term rental pricing across Milan's 88 administrative neighborhoods (*Nuclei d'Identità Locale* – NIL).

## Repository Structure
- `urban_amenities_rental_price_Milan.ipynb`: Main Jupyter Notebook containing data cleaning, geospatial joins (`EPSG:4326` and `EPSG:32632`), Composite Service Index computation, statistical correlation tests, and spatial visualizations.
- `listings.csv`: Inside Airbnb geolocated listing dataset for Milan.
- `neighbourhoods.geojson`: Official administrative boundaries of Milan's 88 NILs (Comune di Milano Open Data).
- `requirements.txt`: Python dependencies required to reproduce the environment.

## Reproducibility Instructions
1. Clone this repository:
   ```bash
   git clone https://github.com/AndGiova/milan-urban-amenities-rental-pricing
   cd milan-urban-amenities-rental-pricing
   ```
2. Create a virtual environment and install the required Python packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Open urban_amenities_rental_price_Milan.ipynb in Jupyter Notebook or VS Code and run all cells from top to bottom
