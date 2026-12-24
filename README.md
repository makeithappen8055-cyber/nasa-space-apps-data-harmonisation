# Punjab Fire Calendar — Data Pipeline

An independent engineering workspace documenting my data engineering and research contributions to the NASA Space Apps Challenge project **Harmonization of MODIS and VIIRS Hot Spots**.

The work focuses on building a satellite-based data pipeline for understanding historical fire activity through NASA FIRMS observations.

## Project Context

Satellite instruments such as MODIS and VIIRS provide valuable active-fire observations. However, their observations differ because of sensor characteristics, spatial resolution, observation times and detection capabilities.

This project investigates how historical observations from these sensors can be organised, compared and analysed to support a more consistent understanding of fire activity.

The initial study region for the NASA Space Apps project was Punjab, India.

## My Contributions

My individual work in the collaborative project focused on:

- NASA FIRMS historical data acquisition.
- MODIS and VIIRS dataset handling.
- Data cleaning and standardisation.
- AOI-based geographical filtering.
- Spatial grid aggregation.
- Temporal summaries.
- MODIS–VIIRS comparison and harmonisation experiments.
- Preliminary validation and documentation.

This repository presents my individual engineering work and subsequent development. It is not a replacement for the original team submission.

## Data Sources

The project uses NASA Fire Information for Resource Management System (FIRMS) active-fire observations.

Initial satellite products:

- MODIS Terra Standard Processing (`MODIS_SP`)
- VIIRS Suomi-NPP Standard Processing (`VIIRS_SNPP_SP`)

Additional VIIRS products may be explored in future development.

Data source: NASA FIRMS.

## Pipeline Overview

The data workflow is organised into the following stages:

1. **Acquisition:** Retrieve historical satellite observations for a selected area and date range.
2. **Cleaning:** Validate and standardise downloaded observations.
3. **Geographical filtering:** Retain observations within the study region.
4. **Spatial aggregation:** Organise observations into a common spatial grid.
5. **Temporal aggregation:** Generate daily, weekly and monthly summaries.
6. **Sensor comparison:** Examine differences between MODIS and VIIRS observations.
7. **Harmonisation research:** Investigate sensor-specific methods for making historical activity comparisons more meaningful.
8. **Validation:** Evaluate results and document methodological limitations.

## Repository Structure

```text
pipeline/
    acquisition/
    processing/
    analysis/

tests/
docs/
outputs/
examples/
```

## Methodological Approach

The project preserves the original sensor observations rather than treating MODIS and VIIRS as interchangeable measurements.

The initial approach focuses on sensor-specific activity patterns and comparisons over a common geographical and temporal framework.

Any cross-sensor adjustment must be evaluated against the available overlap period and documented validation results. No universal sensor equivalence is assumed.

## Current Development Status

This repository is an ongoing engineering workspace.

Implemented components, experimental components and planned improvements will be documented separately. Results will be labelled according to their validation status.

## Limitations

- MODIS and VIIRS have different sensor characteristics.
- Satellite observations do not represent every fire event.
- FIRMS observations are subject to detection and observation limitations.
- Bounding-box acquisition can retrieve observations outside the exact selected polygon; geographical filtering is required.
- Cross-sensor comparisons must account for differences in observation coverage and detection behaviour.

## Original Team Project

This work originated as part of the NASA Space Apps Challenge collaborative project:

**Harmonization of MODIS and VIIRS Hot Spots**

Original team repository:  
https://github.com/akshitagarg19/Harmonization-of-MODIS-and-VIIRS-Hot-Spots

The original team repository contains the collaborative submission and should be consulted for the complete project.

## Future Development

Planned improvements include:

- More robust global AOI support.
- Date-line-crossing geometry handling.
- Improved acquisition reliability and caching.
- Expanded automated testing.
- Better sensor-comparison validation.
- Reproducible analytical reports.

## Author's Scope

This repository documents my individual contributions and continued engineering work associated with the collaborative NASA Space Apps Challenge project.
