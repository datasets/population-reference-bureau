<a className="gh-badge" href="https://datahub.io/core/population-reference-bureau"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

# Population Reference Bureau

In 2019 children under 15 were 41% of Africa's population, 16% of Europe's and 26% of the world's. 21 international indicators (population and its projections to 2035 and 2050, births, deaths, fertility, infant mortality, life expectancy, urban share, HIV, household size, income) for 209 countries and 24 regions in 2019, and 18 US indicators (population, age structure, births, deaths, poverty, income, migration, race and ethnicity) by state and, for most, by county, 1999 to 2018, from the [Population Reference Bureau](https://www.prb.org/). A frozen snapshot: PRB retired the download service the updater used, so nothing after the 2020 collection.

This is a frozen snapshot and is no longer updated: PRB retired the datacenter.prb.org download service the updater used (it now redirects to the World Population Data Sheet site), so the data dates from the 2020 collection.

## What each file holds

Every file has the same four columns: `Type` (world, sub-region, country, state or county), `TimeFrame` (year or years), `Data` (the value) and `NameFIPS` (the place and its code). `n/a` means PRB gives no figure.

| File | Indicator | Unit |
| --- | --- | --- |
| international-age15 | Percent of Population Under Age 15 | share of 1, so 0.25 is 25% |
| international-age65 | Percent of Population Ages 65 and Older | share of 1, so 0.25 is 25% |
| international-births | Births per 1,000 Population | per 1,000 people a year |
| international-deaths | Deaths per 1,000 Population | per 1,000 people a year |
| international-fertility | Total Fertility Rate | children per woman |
| international-fp-demand-satisfied-married | Demand Satisfied by Modern Methods Among Married Women | share of 1, so 0.25 is 25% |
| international-fp-total-modern | Percent of Married Women 15-49 Using Contraception, Modern Methods | share of 1, so 0.25 is 25% |
| international-fp-unmet-total | Unmet Need, Total | share of 1, so 0.25 is 25% |
| international-gross-national-income | Gross National Income per Capita PPP, 2018 | US dollars at purchasing power parity |
| international-hh-one-person | Percent of Households With One-Person | share of 1, so 0.25 is 25% |
| international-hh-size-av | Average Household Size | people |
| international-hiv-rate-female | Percent of Females Ages 15-24 With HIV/AIDS | share of 1, so 0.25 is 25% |
| international-hiv-rate-male | Percent of Males Ages 15-24 With HIV/AIDS | share of 1, so 0.25 is 25% |
| international-infant-mortality | Infant Mortality Rate | deaths under age 1 per 1,000 births |
| international-life-expectancy-birth-female | Life Expectancy at Birth, Females | years |
| international-life-expectancy-birth-male | Life Expectancy at Birth, Males | years |
| international-population-2035 | Population mid-2035 | millions of people |
| international-population-2050 | Population mid-2050 | millions of people |
| international-population | Population mid-2019 | millions of people |
| international-rate-natural-increase | Rate of Natural Increase | share of 1, so 0.25 is 25% |
| international-urban | Percent of Population Living in Urban Areas | share of 1, so 0.25 is 25% |
| us-age18 | Percent of the Population Under Age 18 | share of 1, so 0.25 is 25% |
| us-age65 | Percent of the Population Ages 65 and Older | share of 1, so 0.25 is 25% |
| us-bachelors-degree | Percent of Adults Ages 25 and Older Who Have Completed a Bachelor's Degree or Higher | share of 1, so 0.25 is 25% |
| us-births | Total Births | number in the year |
| us-deaths | Total Deaths | number in the year |
| us-elderly-support-ratio | Elderly Support Ratio | people of working age for each person aged 65 or over |
| us-fertility | Total Fertility Rate | children per woman |
| us-foreign-born | Percent of the Population Born Outside of the United States | share of 1, so 0.25 is 25% |
| us-gini | Gini Index of Income Inequality | index from 0 to 100 |
| us-income | Median Household Income | US dollars, adjusted for inflation |
| us-living-alone | Percent of the Population Living Alone | share of 1, so 0.25 is 25% |
| us-marriage-age-men | Median Age at First Marriage, men | years |
| us-marriage-age-women | Median Age at First Marriage, women | years |
| us-migration | Net Migration Counts | net number of people over the period |
| us-population-change | Percent Population Change | share of 1, so 0.25 is 25% |
| us-population | Total Population | people |
| us-poverty | Percent of the Population Living in Poverty | share of 1, so 0.25 is 25% |
| us-race-ethnicity | Percent of the Population That Are Racial/Ethnic Minorities | share of 1, so 0.25 is 25% |

In the two HIV files a 0 means less than 0.1%, not none.

The world files are all marked 2019, the year of the data sheet, but some figures are older: income per person and HIV rates are for 2018, household sizes come from each country's latest census or survey since 2010, and contraceptive use from surveys since 2005. US income is adjusted for inflation, to about 2017 dollars, so the 1999 figures are nearly half as much again as those the census reported at the time.

## Source and terms

The world figures are those of PRB's [2019 World Population Data Sheet](https://www.prb.org/app/uploads/2019/09/2019-world-population-data-sheet.pdf). The US figures came from PRB's US data centre, now closed, which took them from the US Census Bureau and the National Center for Health Statistics. PRB holds the copyright on its data sheet, so the public domain label here covers only our packaging of the figures: credit PRB when you use them.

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

