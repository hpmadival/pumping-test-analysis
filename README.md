# Pumping Test Analysis: Theis and Cooper–Jacob

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/pumping-test-analysis/blob/main/Pumping-Test-Theis-and-Cooper-Jacob.ipynb)

Find aquifer transmissivity and storativity from pumping test drawdown with the Theis solution and the Cooper–Jacob straight-line method.

A ready-to-run Google Colab notebook for water resources and hydrology students. It explains the theory in plain English, works through it step by step in Python, and ends with exercises.

**What you will learn**

1. What **transmissivity (T)** and **storativity (S)** mean for a confined aquifer.
2. Fit the **Theis solution** to drawdown measured in an observation well.
3. Use the **Cooper–Jacob straight-line method** and check when it is valid.

**The setting:** a well pumps at a constant rate Q from a confined aquifer. An observation well at distance r records how far the water level drops (drawdown, s) over time. The shape of that drawdown curve tells us how easily water moves through the aquifer (T) and how much water it releases from storage (S).

$$s = \frac{Q}{4\pi T}\,W(u), \qquad u = \frac{r^2 S}{4 T t}, \qquad W(u) = \int_u^\infty \frac{e^{-y}}{y}\,dy$$

$W(u)$ is the "well function" — in Python it is simply `scipy.special.exp1(u)`.

## How to use it

1. Click **Open in Colab** above (you need a Google account).
2. Press **Runtime → Run all**, or run cells one by one with **Shift + Enter**.
3. The notebook **makes its own sample data**, built so that the true answer is known — you can check that each method recovers it.
4. To use **your own data**, set `USE_MY_OWN_DATA = True` in the data cell and upload a CSV. The required columns are written just above that cell.
5. Download the results table as CSV at the end. Use **File → Save a copy in Drive** to keep your changes.

Only NumPy, pandas, SciPy and Matplotlib are used — all pre-installed on Colab.

## References
Theis (1935); Cooper & Jacob (1946); Todd & Mays, *Groundwater Hydrology*, ch. 4; Raghunath, *Ground Water*, ch. 5.

## Other notebooks in this series

| # | Notebook | Open |
|---|---|---|
| 01 | [Rainfall Data Checks and Areal Rainfall](https://github.com/hpmadival/rainfall-data-checks) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/rainfall-data-checks/blob/main/Rainfall-Data-Checks.ipynb) |
| 02 | [Flood Frequency Analysis](https://github.com/hpmadival/flood-frequency-analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/flood-frequency-analysis/blob/main/Flood-Frequency-Analysis.ipynb) |
| 03 | [Intensity–Duration–Frequency (IDF) Curves](https://github.com/hpmadival/idf-curves) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/idf-curves/blob/main/IDF-Curves.ipynb) |
| 04 | [Streamflow Analysis: Baseflow, Flow Duration Curve and Low Flows](https://github.com/hpmadival/streamflow-baseflow-fdc) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/streamflow-baseflow-fdc/blob/main/Streamflow-Baseflow-and-Flow-Duration.ipynb) |
| 05 | [Unit Hydrograph](https://github.com/hpmadival/unit-hydrograph) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/unit-hydrograph/blob/main/Unit-Hydrograph.ipynb) |
| 06 | [Runoff Estimation: SCS Curve Number and Rational Method](https://github.com/hpmadival/scs-cn-rational-method) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/scs-cn-rational-method/blob/main/SCS-CN-and-Rational-Method.ipynb) |
| 07 | [Evapotranspiration: FAO-56 Penman–Monteith and Hargreaves](https://github.com/hpmadival/evapotranspiration-fao56) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/evapotranspiration-fao56/blob/main/Evapotranspiration-FAO56.ipynb) |
| 08 | [Rainfall–Runoff Modelling with GR4J](https://github.com/hpmadival/gr4j-rainfall-runoff-model) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/gr4j-rainfall-runoff-model/blob/main/GR4J-Rainfall-Runoff-Model.ipynb) |
| 09 | [Flood Routing: Muskingum and Modified Puls](https://github.com/hpmadival/flood-routing-muskingum-puls) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/flood-routing-muskingum-puls/blob/main/Flood-Routing-Muskingum-and-Reservoir.ipynb) |
| 10 | **Pumping Test Analysis: Theis and Cooper–Jacob** (this one) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/pumping-test-analysis/blob/main/Pumping-Test-Theis-and-Cooper-Jacob.ipynb) |
| 11 | [Drought (SPI) and Trend Analysis](https://github.com/hpmadival/drought-spi-trend-analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/drought-spi-trend-analysis/blob/main/Drought-SPI-and-Trend-Analysis.ipynb) |
| 12 | [Reservoir Sizing: Mass Curve and Sequent Peak](https://github.com/hpmadival/reservoir-sizing-sequent-peak) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hpmadival/reservoir-sizing-sequent-peak/blob/main/Reservoir-Sizing-Mass-Curve-and-Sequent-Peak.ipynb) |

## Links

| What | Link |
|---|---|
| GitHub repository | https://github.com/hpmadival/pumping-test-analysis |
| Open in Colab | see the button at the top |
| Series index | https://github.com/hpmadival/hydrology-colab-notebooks |
| Website (GitHub Pages) | *add link here* |
| Video walkthrough | *add link here* |
| Paper or report | *add link here* |

## License

MIT — free to use, change and share for teaching and research.
