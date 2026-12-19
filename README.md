<a className="gh-badge" href="https://datahub.io/core/population-reference-bureau"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

# Population Reference Bureau

In 2019 children under 15 were 41% of Africa's population, 16% of Europe's and 26% of the world's. 21 international indicators (population and its projections to 2035 and 2050, births, deaths, fertility, infant mortality, life expectancy, urban share, HIV, household size, income) for 209 countries and 24 regions in 2019, and 18 US indicators (population, age structure, births, deaths, poverty, income, migration, race and ethnicity) by state and, for most, by county, 2000 to 2018, from the [Population Reference Bureau](https://www.prb.org/data/). A frozen snapshot: PRB retired the download service the updater used, so nothing after the 2020 collection.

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

