# Animated Progression: EU Renewable Energy & Data Centre Sustainability

## Project Overview

This repository houses the analytical work and animated data visualizations exploring two critical facets of Europe's sustainable transition: the **evolution of renewable energy usage within the European Union** and the **sustainability challenges and opportunities presented by data centre waste heat recovery**.

This project is a part of research that has culminated in an article for [Impakter.com][1] and a newsletter for the CEU Quant Lab Markets & Insights, focusing on the intricate relationship between technological advancement, economic growth, and environmental stewardship.

## Methodology: Animated Data Visualizations

The core methodology of this project revolves around creating dynamic, animated data visualizations. These animations serve to illustrate complex trends and changes over time, providing a more intuitive understanding of the data than static charts. The visualizations are generated using Python, leveraging libraries such as `pandas` for data manipulation and `matplotlib.animation` for creating the animated sequences.

### Key Technical Components:

*   **Data Processing**: Utilizing `pandas` for efficient handling and transformation of large datasets from sources like Eurostat and EmberData.
*   **Animation**: Employing `matplotlib.animation` to generate time-series animations that depict changes in renewable energy capacity, GDP per capita, and other relevant indicators across EU member states.
*   **Data Sources**: The project primarily draws upon data from:
    *   **EmberData**: For comprehensive electricity generation and demand data, particularly focusing on renewable sources.
    *   **Eurostat**: For macroeconomic indicators such as GDP per capita, and potentially other energy-related statistics.

## Theoretical Context & Key Insights

### EU Renewable Energy Transition: Decoupling and Capacity Utilization

The European Union is at the forefront of a global push towards a sustainable energy future. This project investigates the progress of this transition, particularly focusing on the concept of **decoupling**—the ability of an economy to grow without a proportional increase in environmental pressure, specifically energy consumption from fossil fuels. 

We observe the growth in renewable energy capacity across the EU, as highlighted in the Impakter article [2]:

> "A record 692 GW of renewable energy capacity was added globally in 2025, pushing total worldwide renewable power capacity to **5.14 terawatts — 49% of global installed power capacity**."

However, it is crucial to distinguish between **installed capacity** and **actual electricity generation**. Installed capacity represents the maximum potential output, while actual generation reflects the energy actively flowing through the grid. This distinction raises important questions:

*   **Leading Question**: How effectively is the EU utilizing its installed renewable energy capacity? What factors (e.g., grid infrastructure, storage solutions, intermittency) influence the gap between capacity and actual generation?
*   **Leading Question**: What are the regional disparities in renewable energy adoption and utilization within the EU, and what socio-economic or policy factors contribute to these differences?

### Data Centre Sustainability: Water Usage and Waste Heat Recovery

As digital transformation accelerates, data centres have become critical infrastructure, but their environmental footprint, particularly concerning energy and water consumption, is growing. This project also delves into the sustainability of data centres, with a specific focus on **water usage for cooling** and the potential for **waste heat recovery**.

The Impakter article [3] sheds light on the significant water demands:

> "Global data centre water consumption is currently estimated at 560 billion litres per year — roughly equivalent to flushing every toilet in Germany for a year. By 2030, that figure is projected to roughly double, to over **1 trillion litres annually**."

We explore the various cooling technologies and their water intensity, noting that liquid cooling is becoming unavoidable for high-density AI workloads. This presents a complex trade-off:

*   **Leading Question**: How can data centres optimize their cooling strategies to minimize both water and energy consumption, especially in the face of increasing AI computational demands?
*   **Leading Question**: What regulatory frameworks and policy incentives are needed to encourage widespread adoption of waste heat recovery systems from data centres, transforming them from environmental burdens into community assets?

## Project Structure

```
AnimatedProgression/
├── EmberData/                  # Notebooks and data related to EmberData analysis
│   ├── cee.ipynb
│   ├── cee_group.mp4
│   ├── conventional_version.ipynb
│   ├── europe_yearly_full_release_long_format.csv
│   ├── h_gdp_europe.ipynb
│   ├── high_gdppc_group.mp4
│   ├── integer_coloured_version.ipynb
│   ├── integer_version.ipynb
│   ├── l_gdp_europe.ipynb
│   ├── low_gdppc_group.mp4
│   ├── m_gdp_europe.ipynb
│   ├── mid_gdppc_group.mp4
│   └── my_animation.mp4
├── Eurostat/                   # Notebooks and data related to Eurostat analysis
│   ├── corr_calc.ipynb
│   ├── h_gdp.ipynb
│   ├── high_gdppc_group.mp4
│   ├── l_gdp.ipynb
│   ├── low_gdppc_group.mp4
│   ├── low_gdppc_group_vert.mp4
│   ├── m_gdp.ipynb
│   ├── mid_gdppc_group.mp4
│   └── nrg_ind_ren$defaultview_linear_2_0.csv
└── README.md
```

## Installation and Usage

To replicate the analysis and generate the animated visualizations, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/FedorSukhoi/AnimatedProgression.git
    cd AnimatedProgression
    ```

2.  **Create a virtual environment and install dependencies:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    pip install -r requirements.txt # Assuming a requirements.txt exists or list specific packages
    ```
    *(Note: A `requirements.txt` file is recommended to list all Python dependencies, such as `pandas`, `matplotlib`, `seaborn`, etc.)*

3.  **Run the Jupyter Notebooks:**
    Launch Jupyter Lab or Jupyter Notebook from the repository root:
    ```bash
    jupyter lab
    ```
    Navigate to the `EmberData/` or `Eurostat/` directories and open the `.ipynb` files to explore the code and generate the animations.

## Future Enhancements

*   **Interactive Visualizations**: Explore libraries like Plotly or Bokeh for interactive web-based visualizations.
*   **Advanced Data Sources**: Integrate additional data from national energy agencies or environmental databases.
*   **Predictive Modeling**: Develop models to forecast renewable energy penetration or data centre energy demands.
*   **Policy Analysis**: Incorporate policy data to analyze the impact of regulations on energy transition and data centre sustainability.

## References

[1]: https://impakter.com/author/fedor-sukhoi/ "Fedor Sukhoi, Author at Impakter"
[2]: https://impakter.com/half-of-the-worlds-power-capacity-is-now-renewable/ "Nearly Half the World’s Power Capacity Is Now Renewable — What That Really Means - Impakter"
[3]: https://impakter.com/is-water-usage-in-ai-data-centres-sustainable/ "Is Water Usage in AI Data Centres Sustainable? - Impakter"
