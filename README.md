## Land Use / Land Cover (LULC) — Ilaje (2015)

A 2015 LULC classification for Ilaje derived from **Landsat 8** imagery obtained via **USGS** and processed in **ArcMap** using **Maximum Likelihood Classification**.

| LULC Class | Pixel Count | Share (%) |
| :--- | ---: | ---: |
| Dense Vegetation | 762,777 | 47.42 |
| Sparse Vegetation | 337,804 | 21.00 |
| Spare Land | 266,872 | 16.59 |
| Built Up | 193,656 | 12.04 |
| Water Bodies | 47,314 | 2.94 |
| **Total** | **1,608,423** | **100.00** |

![Ilaje 2015 LULC Map](<Ilaje 2015 LULC.jpg>)

### Methodology (ArcMap — Maximum Likelihood Classification)
1. **Data Acquisition & Prep:** Downloaded 2015 Landsat 8 scenes from USGS, clipped to the Ilaje study boundary, and created the target band composite.
2. **Training Samples:** Opened the **Image Classification** toolbar, drew polygons for each LULC class across distinct spectral signatures, and inspected histograms/scatterplots to reduce overlap.
3. **Signature File:** Merged training samples per class and saved the `.gsg` signature file.
4. **Classification:** Ran **Maximum Likelihood Classification** (`Spatial Analyst Tools > Multivariate > Maximum Likelihood Classification`) using the signature file to generate the classified raster.
5. **Post-Processing & Summary:** Exported the attribute table (`Count`), calculated class percentages in Excel, and finalized the map layout.
