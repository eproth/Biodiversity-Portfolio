# Biodiversity Portfolio

This project analyzes biodiversity data from several U.S. national parks to understand species diversity, conservation status, and protection rates. Using Python and data science libraries, the analysis explores patterns in species observations and highlights at-risk groups to inform conservation efforts.

## Project Overview
- **Goal:** Explore and analyze species and observation data to uncover trends in biodiversity and conservation across national parks.
- **Datasets:**
  - `species_info.csv`: Contains species categories, scientific and common names, and conservation status.
  - `observations.csv`: Records the number of times each species was observed in different national parks.

## Key Objectives
- Assess the diversity and conservation status of species across parks.
- Identify which categories of species are most at risk.
- Analyze the distribution and protection rates of specific groups, such as bats.
- Use statistical methods to test for significant differences in protection rates among species categories.

## Main Steps
1. **Import Libraries:** Load essential Python libraries for data analysis and visualization (pandas, numpy, seaborn, matplotlib).
2. **Load and Inspect Data:** Read the CSV files and examine their structure and contents.
3. **Explore Data:**
   - Analyze species diversity and conservation status.
   - Examine the number of observations per park.
   - Investigate protected vs. unprotected species.
4. **Statistical Analysis:**
   - Perform chi-square tests to compare protection rates between species categories.
5. **Insights:**
   - Summarize findings, such as which species are most at risk and which parks have the highest observations of protected species.

## Results Summary
- Most species are not currently under threat, but mammals and birds have higher rates of protection.
- Significant differences exist in protection rates between some categories (e.g., mammals vs. reptiles).
- Bats are the most commonly observed mammals, with their populations varying across parks.
- Yellowstone and Bryce National Parks have more sightings of protected bats, while Great Smoky Mountains National Park has more non-protected bat observations.

## How to Run
1. Clone this repository and navigate to the project folder.
2. Open `biodiversity.ipynb` in Jupyter Notebook or VS Code.
3. Run the notebook cells in order to reproduce the analysis and visualizations.

## Requirements
- Python 3.x
- pandas
- numpy
- seaborn
- matplotlib
- scipy

Install dependencies with:
```sh
pip install pandas numpy seaborn matplotlib scipy
```

## License
This project is for educational and research purposes.

## Author
- [Panharoth Ear]

---

Feel free to contribute or suggest improvements!
