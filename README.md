# COPENHAGEN BUILDING LIDAR METRICS


SUMMARY

This dataset provides a demonstration implementation of building-level height and roof geometry metrics derived from airborne LiDAR data for Copenhagen. It serves as a building-level physical reference layer, enriching authoritative building footprints with consistent physical metrics.

LiDAR points were normalized to ground, associated with individual building footprints, and summarized using robust height statistics to represent dominant building heights. Roof slope and aspect were estimated from the prevailing roof plane for each footprint, and buildings with insufficient LiDAR coverage were excluded.

The id field in the CSV corresponds to the id field in the associated GeoPackage.


METADATA OVERVIEW

All elevation values are expressed in meters (m).
Volume values are expressed in cubic meters (m³).
Slope and aspect are expressed in degrees (°), with aspect measured clockwise from geographic north.

Roof geometry is characterized using the RANSAC (Random Sample Consensus) algorithm for plane fitting applied to LiDAR point clouds, providing stable and robust estimates of roof slope and aspect even in the presence of noise or local irregularities.


BUILDING METRICS

Parameter — Description

id
Unique identifier of the building footprint.

area_m2
Horizontal surface area of the building footprint, measured in square meters.

n_points
Number of LiDAR points within the building footprint used for metric computation.

max_height
Maximum elevation value within the building footprint, representing the highest observed point (e.g., roof elements or structural features).

p95_height
The 95th percentile of elevation values within the footprint. Represents the elevation below which 95% of LiDAR points fall and serves as a robust estimate of dominant building height, reducing sensitivity to outliers such as antennas or noise.

p90_height
The 90th percentile of elevation values within the footprint.

p80_height
The 80th percentile of elevation values within the footprint.

p50_height
The 50th percentile (median) of elevation values within the footprint, representing the central tendency of the vertical point distribution.

spread_95_50
Difference between the 95th percentile height and the median height, representing vertical variability within the footprint.

decision_height
Selected representative building height derived from percentile values, based on point density and vertical variability.

roof_slope_deg
Mean roof slope derived from the dominant roof plane fitted using RANSAC.

roof_aspect_deg
Dominant roof aspect derived from the fitted RANSAC plane, expressed in degrees azimuth, where 0° corresponds to geographic north.

volume_m3
Estimated building volume above ground, calculated explicitly as footprint area (area_m2) multiplied by the selected representative height (decision_height). This provides a simplified volumetric proxy representing dominant building mass rather than detailed architectural volume.


SOURCE DATA

Horizontal CRS:
ETRS89 / UTM 32N (EPSG:25832)

Vertical CRS:
DVR90 (EPSG:5799)

Point cloud density:
4–5 points/m² (2014–2015), ~8 points/m² (2018→); vertical accuracy better than 6 cm RMS (1σ)

LiDAR point cloud data attribution (derived)

Contains data from DHM/Punktsky © Klimadatastyrelsen, Dataforsyningen – CC BY 4.0
https://creativecommons.org/licenses/by/4.0/deed.da
https://dataforsyningen.dk/data/3931

Building footprint vector data attribution

Contains data from INSPIRE Buildings, Denmark, published by Dataforsyningen / Klimadatastyrelsen – CC BY 4.0.
https://creativecommons.org/licenses/by/4.0/
Modifications were made.


LICENSE & USE

This dataset is shared as a demonstration dataset and is licensed for non-commercial use only.

You are welcome to explore the data, run analyses, and build examples or visualisations from it. Any public use should include appropriate attribution.

For most applications, it is recommended to use the decision_height field as the representative building height, rather than the maximum height value, which may reflect isolated features or noise.

Buildings with fewer than 30 LiDAR points within the footprint were excluded from the calculations and are not included in the dataset.

Attribution:
Surla, M. (2026). Copenhagen Building LiDAR Metrics.

License:
Creative Commons Attribution–NonCommercial (CC BY-NC)

The Creative Commons Attribution–NonCommercial (CC BY-NC 4.0) license applies only to the derived building metrics table provided as building_metrics_copenhagen.csv.

Any building footprint geometry or source-derived vector data included in this record is licensed separately under Creative Commons Attribution 4.0 (CC BY 4.0), as specified in the SOURCE DATA section.


DISCLAIMER 

While every effort has been made to ensure the accuracy of this dataset, it is offered as is and may contain errors.

Users are encouraged to review the data before applying it to detailed or critical work.

By using this dataset, you acknowledge that the author is not liable for any decisions or actions taken based on the data provided.


PROJECT CONTEXT

This dataset is provided as a technical reference implementation.
Further context on scope, coverage, and applicability is available at: https://greyscalar.com/
