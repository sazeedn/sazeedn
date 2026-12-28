# Computational Hydrologist
I am Nafis Sazeed, a hydrologist who builds and calibrates numerical models of groundwater systems and flood prediction. I am a postdoctoral research fellow at Central Michigan University, and I completed my PhD in hydrology at New Mexico Tech in 2026.

[Google Scholar](https://scholar.google.com/citations?user=fjnjE7MAAAAJ) · [Latest paper: how fresh water was trapped under the continental shelf](https://doi.org/10.1029/2025WR041210)

![Animated cross-section of a continental shelf over 500,000 years, showing sediment type, groundwater salinity and sea level: fresh water moves out under the shelf when sea level falls and is partly trapped when it rises](assets/shelf_combined.gif)

*Simulated sediment (top) and groundwater salinity (middle) co-evolution over 500,000 years of sea level change (bottom). Black lines in the top panel mark every 25,000 years.*

## Research

**Fresh water beneath the seafloor.** Sea level has risen and fallen by more than 100 m over the last 500,000 years, and rivers have kept building the continental shelf outward. I couple a sediment transport model ([Sequence](https://github.com/sequence-dev/sequence)) to a [variable-density groundwater model](https://doi.org/10.5281/zenodo.14920334) to explore where fresh water was trapped offshore. Models that ignore this burial history can overestimate offshore fresh groundwater by more than 200%.

**Saltwater in the Bengal Delta.** I study how a fast-growing coastline traps seawater in aquifers on land, and I helped collect the magnetotelluric data that revealed deep fresh groundwater in coastal Bangladesh.

**Flood prediction in Michigan.** I calibrate WRF-Hydro, the model behind the National Water Model, for rivers in Michigan's Lower Peninsula using ensemble methods (PEST++ iES) on HPC clusters. I also compare the National Water Model with LSTM neural networks at stream gages.

## Code

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sazeedn/WRR_Sequence"><img src="assets/card_shelf.png" alt="Cross-section of simulated river, shoreface, shelf and slope deposits"></a>
<br><b><a href="https://github.com/sazeedn/WRR_Sequence">WRR_Sequence</a></b> · MATLAB · Julia
<br>Groundwater flow and salt transport on a moving mesh, driven by Sequence output. Developed with Vaughan Voller, Mark Person and Loc Luong. <a href="https://doi.org/10.5281/zenodo.17497598">Archived on Zenodo</a>.
</td>
<td width="50%" valign="top">
<a href="https://github.com/sazeedn/Michigan-LSTM-vs-NWM"><img src="assets/card_gages.png" alt="Map of stream gages and their watersheds in Michigan's Lower Peninsula"></a>
<br><b><a href="https://github.com/sazeedn/Michigan-LSTM-vs-NWM">Michigan-LSTM-vs-NWM</a></b> · Python
<br>Compares an LSTM with the National Water Model v3.0 at stream gages in Michigan's Lower Peninsula. In progress.
</td>
</tr>
</table>

## Publications

- **Sazeed, N.**, et al. (2026). The effects of Late Pleistocene sea-level fluctuations and sediment transport processes on the sequestration of fresh and brackish water in continental shelf environments. *Water Resources Research*, 62. [doi:10.1029/2025WR041210](https://doi.org/10.1029/2025WR041210)
- Le, H., Key, K., Steckler, M. S., **Sazeed, N.**, et al. (2025). Buried deep freshwater reserves beneath salinity-stressed coastal Bangladesh. *Nature Communications*, 16, 10740. [doi:10.1038/s41467-025-65770-4](https://doi.org/10.1038/s41467-025-65770-4)
- Voller, V. R., **Sazeed, N.**, et al. (2025). Onshore entrapment of seawater in coastal aquifers by rapid coastline progradation. *Water Resources Research*, 61. [doi:10.1029/2024WR038157](https://doi.org/10.1029/2024WR038157)
- Person, M. A., & **Sazeed, N.** (2022). Continental brackish groundwater resources. In *Unconventional Water Resources*. Springer. [doi:10.1007/978-3-030-90146-2_6](https://doi.org/10.1007/978-3-030-90146-2_6)

## Tools

**Languages:** `Python` `Julia` `MATLAB`

**Models:** `WRF-Hydro` `MODFLOW 6` `FloPy` `MT3DMS` `GMS` `PEST++` `Sequence` `Landlab`

**Python data tools:** `xarray` `GeoPandas` `Dask`

**Computing:** `Linux` `Slurm` `Git`

**Software:** `ArcGIS Pro` `ERDAS Imagine` `QGIS` `GSTools` `ParaView`
