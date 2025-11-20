# AI Coding Agent Instructions for Draft_Adoption_Model

## Project Overview
The `Draft_Adoption_Model` repository contains iterations of NV5's Demand Side Management Energy Efficiency (EE) Adoption models. The project includes various notebooks, Python scripts, and data files to simulate and analyze adoption curves, market interactions, and technical potentials.

## Key Components

### Notebooks
- **Primary Analysis Notebooks**: These include `Tech_Potential_All_Markets.ipynb`, `Tech_Potential_All_Markets_excel_input.ipynb`, and others in the root directory. They are used for analyzing technical potential and adoption models.
- **Archived Notebooks**: Located in the `Archive/` folder, these notebooks contain older or experimental analyses, such as `Distrupters_Adoption_Model.ipynb` and `Market_interactions_adopt_Model.ipynb`.

### Python Scripts
- **Core Scripts**: 
  - `def_adoption_curve.py`: Defines adoption curve functions.
  - `stock_flow_animation.py`: Handles animations for stock and flow models.
- **Archived Scripts**: Found in `Archive/`, these include older or supplementary scripts.

### Data Files
- **Primary Data**: `bubbles_1.csv` in the root directory.
- **Archived Data**: Located in `Archive_data/`, such as `bubbles_2.csv` and `df_years.csv`.

## Developer Workflows

### Running Notebooks
1. Open the desired `.ipynb` file in Jupyter or VS Code.
2. Ensure the required Python environment is activated.
3. Execute cells sequentially, resolving any missing dependencies.

### Debugging
- Use the `testing.ipynb` notebook for isolated testing of functions.
- For animations, run `stock_flow_animation.py` directly to verify outputs.

### Data Updates
- Place new data files in the appropriate directory (`Archive_data/` for older data).
- Update file paths in notebooks/scripts as needed.

## Project-Specific Conventions
- **File Organization**: Active notebooks and scripts are in the root directory, while older versions are in `Archive/`.
- **Naming**: Use descriptive names for notebooks and scripts to indicate their purpose (e.g., `Tech_Potential` for technical potential analysis).
- **Data Handling**: Keep raw data in `.csv` format and document any preprocessing steps in the relevant notebook.

## Integration Points
- **External Libraries**: Ensure `pandas`, `numpy`, and `matplotlib` are installed.
- **Cross-Component Communication**: Notebooks often import functions from scripts in the `Archive/` folder. Verify imports are correct when moving files.

## Examples
- **Adoption Curve Function**: See `def_adoption_curve.py` for reusable functions.
- **Stock and Flow Animation**: Refer to `stock_flow_animation.py` for animation logic.

## Notes
- This repository is under active development. Archive older files instead of deleting them.
- Document any major changes in the `README.md` file.

---

For further questions, consult the `README.md` or contact the repository owner.