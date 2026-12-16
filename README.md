# GUI-for-SP23-GMM
This repository includes an exe file to run the Sedaghati and Pezeshk (2023) GMM for different input values, plots the distance scaling and response spectra and save the results in an excel file. Just downnload the zip file, unzip it, and double click on GroundMotionGUI_compact_v2.exe and you will see the GUI.
<img width="1176" height="769" alt="image" src="https://github.com/user-attachments/assets/64bd456f-3c2a-4c5b-b11e-2457c3ae7298" />


# Sedaghati & Pezeshk (2023) GMM using NGA-West2

A Windows desktop interface for exploring machine-learning-based ground-motion
predictions for shallow crustal earthquakes in active tectonic regions.

The application combines four trained models (ANN, KRR, RFR, and SVR) with
equal weights in natural-log space. It plots distance scaling and 5%-damped
pseudo-spectral acceleration (PSA) response spectra.

## Run the Windows application

1. Download `GroundMotionGUI_compact_v2.zip` from the project's release assets.
2. Extract the entire ZIP file.
3. Open the extracted `GroundMotionGUI_compact_v2` folder.
4. Double-click `GroundMotionGUI_compact_v2.exe`.

Python does not need to be installed. Keep the executable and the `_internal`
folder together; the executable by itself is not sufficient. The application is
packaged for 64-bit Windows.

## Inputs

| Input | Allowed range | Default |
| --- | --- | --- |
| VS30 | 150-1500 m/s | 400 m/s |
| ZTOR | 0-20 km | 5 km |
| Magnitude (M) | 3-8 | 3.5, 4.5, 5.5, 6.5, 7.5 |
| Distance for response | 1-300 km | 30 km |

Enter multiple magnitudes as comma-separated values. Fractional response
distances are accepted. Select PGA, PGV, PGD, or an available PSA period
between 0.01 and 10 seconds, then click **Generate plots**.

The left plot shows the selected ground-motion measure versus rupture distance.
The right plot shows response spectra at the specified distance for each
selected magnitude.

## Save results

Click **Save Results** and choose a location for the Excel workbook. Generate
the plots again before saving if you change any inputs.

The workbook contains one sheet for PGA, each available PSA period, PGV, and
PGD. Each sheet has rupture distances from 1 to 300 km and one column per
selected magnitude. PGA and PSA are in g, PGV is in cm/s, and PGD is in cm.


## Citation

Sedaghati, F. and S. Pezeshk (2023). Machine Learning-Based Ground Motion
Models for Shallow Crustal Earthquakes in Active Tectonic Regions,
*Earthquake Spectra*.
