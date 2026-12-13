<a className="gh-badge" href="https://datahub.io/core/population-reference-bureau"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

# Population Reference Bureau

Curated data available from the [Population Reference Bureau](https://www.prb.org/data/).

This is a frozen snapshot and is no longer updated: PRB retired the datacenter.prb.org download service the updater used (it now redirects to the World Population Data Sheet site), so the data dates from the 2020 collection.

## Requirements

The requirements can be installed with the following command:

    pip install -r requirements.txt

## Execution

    python collect.py


The clean data that's useful for distribution is located under the
`data` directory like so:

    data
    ├── international
    │   ├── [PACKAGE-NAME]
    │   │   ├── data
    │   │   │   └── international-[PACKAGE-NAME].csv
    │   │   └── datapackage.json
    │   ├── ... other packages ...
    └── us
        ├── [PACKAGE-NAME]
        │   ├── data
        │   │   └── us-[PACKAGE-NAME].csv
        │   └── datapackage.json
        └── ... other packages ...

