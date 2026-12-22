# Large-Scale Rare-Variant Analysis Expands the Genetic Landscape of Parkinson’s Disease

`GP2 ❤️ Open Science 😍`

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25545379.svg)](https://doi.org/10.5281/zenodo.25545379)

**Last updated:** December 2026

## Summary

This is the online repository for the manuscript titled **"Large-Scale Rare-Variant Analysis Expands the Genetic Landscape of Parkinson’s Disease"**.
## Data statement
Data used in the preparation of this article were obtained from the Global Parkinson’s Genetics Program (GP2; https://gp2.org).

All GP2 data are hosted in collaboration with the Accelerating Medicines Partnership in Parkinson’s disease, and are available via application on the website (https://amp-pd.org/register-for-amp-pd). For up-to-date information on GP2 data acquisition, access, and policies, visit https://gp2.org/. Data can be accessed by completing a form on the Accelerating Medicines Partnership in Parkinson’s Disease (AMP®-PD) website (https://amp-pd.org/register-for-amp-pd), and requires approval and a Data Use Agreement signed by your institution.

In this analysis we used GP2 Release 12 data ([10.5281/zenodo.20932193](https://doi.org/10.5281/zenodo.20932193)).

### Helpful Links

- [GP2 Website](https://gp2.org/)
  - [GP2 Cohort Dashboard](https://gp2.org/cohort-dashboard-advanced/)
- [Introduction to GP2](https://movementdisorders.onlinelibrary.wiley.com/doi/10.1002/mds.28494)
  - [Other GP2 Manuscripts (PubMed)](https://pubmed.ncbi.nlm.nih.gov/?term=%22global+parkinson%27s+genetics+program%22)

## Repository Orientation
- The `analyses/` directory includes all analyses discussed in the manuscript.

<pre>
gp2-rare-var-pd-landscape/
├── analyses/
│   ├── 00_Gene_based_associations.ipynb
│   └── 01_plot.ipynb
├── LICENSE
└── README.md
</pre>

## Analysis Notebooks
### Languages: Python and bash
| Directory | Notebooks | Description |
|-----------|-----------|-------------|
|`analyses/`| `00_Gene_based_associations.ipynb` | REGENIE gene-based associations |
|`analyses/`| `01_plot.ipynb` | Generate Miami plots for rare-variant associations for EOPD and LOPD |

## Software
| **Software** | **Version(s)** | **Resource URL** | **RRID** | **Notes** |
|--------------|----------------|------------------|----------|-----------|
|PLINK|1.9/2.0|http://www.nitrc.org/projects/plink|RRID:SCR_001757|Used for genetic analyses.|
|Python Programming Language|3.12.9|http://www.python.org/|RRID:SCR_008394|pandas; numpy; matplotlib; Used for general data wrangling/plotting/analyses|
|Regenie|4.1|https://rgcgithub.github.io/regenie/| NA |Used for rare-variant association tests.|

