# Dataset Catalog

Use this catalog to find candidate data for learning and MVPs. A listing is a starting point, not a guarantee that every dataset is open or suitable: review the terms for the specific dataset, API, and intended use before downloading or publishing results.

## Local and public Ecuador data

- [Ecuador Open Data Portal](https://www.datosabiertos.gob.ec/) — search public-sector datasets and their individual reuse terms.
- [National Institute of Statistics and Censuses (INEC)](https://www.ecuadorencifras.gob.ec/) — census, survey, and statistical publications. Check dataset documentation and conditions for each download.
- [Central Bank of Ecuador (BCE)](https://www.bce.fin.ec/) — economic, monetary, and financial statistics and publications. Confirm the terms and format for the selected resource.

## Tabular data

- [Kaggle Datasets](https://www.kaggle.com/datasets) — broad range of tabular datasets; each dataset has its own license and access conditions, so verify before reuse.
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/) — curated datasets commonly used for analysis and machine-learning exercises; review the license and citation guidance on each dataset page.
- [Awesome Public Datasets](https://github.com/awesomedata/awesome-public-datasets) — a categorized index of datasets. Follow through to the original source and confirm its terms.

## Computer vision and images

- [Roboflow Universe](https://universe.roboflow.com/) — community-hosted computer-vision datasets; inspect the specific project’s license, permitted uses, and export options.
- [Hugging Face Datasets](https://huggingface.co/datasets) — searchable dataset hub, including image datasets; check each dataset card for license, provenance, and usage constraints.

## Open APIs

- [Open-Meteo](https://open-meteo.com/) — weather forecast and historical weather APIs. Review current attribution, usage, and licensing terms before building a project around the service.
- **Public transport APIs:** search for an official municipal or regional GTFS feed or documented API relevant to the project. Verify update frequency, attribution, rate limits, and terms with its provider.
- **Finance APIs:** prefer official public statistical APIs for macroeconomic data. For market or personal-finance APIs, check provider terms, rate limits, redistribution restrictions, and whether the data is appropriate for the intended use.

## Dataset approval checklist

Before adopting a dataset for an MVP, confirm:

- **Open and documented terms:** a clear license or documented permission allows the intended use, and required attribution can be provided.
- **Manageable size:** the data fits local hardware or the available free tier; avoid requiring paid services or large downloads for the core demo.
- **Clear problem statement:** the dataset supports a specific, answerable MVP question, with relevant fields and a reasonable data-quality baseline.
- **Safe and reproducible access:** source and version are documented; no sensitive personal data is exposed; the project can describe how to obtain the data without committing raw files.
