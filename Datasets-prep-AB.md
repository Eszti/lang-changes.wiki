21. How does the use of various communication languages in countries change over time? Which languages grow and which disappear, and what are their characteristics? Are there other factors that correlate with the appearance or disappearance of languages?

__Provided data sources:__

1. https://population.un.org/wpp/
  https://population.un.org/wpp/Download/Standard/Population/

population data -- may be useful as predictors (population, mortality, fertility, migration); no languages found; CSV format

2. https://sedac.ciesin.columbia.edu/data/collection/gpw-v3
again population data, but in raster format -- which may be useful for model building on a finer granularity than country-wise

3. https://www.un.org/development/desa/pd/
similar to 1. 

4. https://data.europa.eu/data/datasets?locale=en&query=language&page=1
Languages are a topic -- to be checked in more detail

 5. https://ec.europa.eu/eurostat/web/education-and-training/data/database
Language skills (definitely one predictor: which languages are learnt)

6. https://www.unhcr.org/refugee-statistics/
usable as predictors

7. https://stats.oecd.org/
again lots of data that may be useful for modelling

8. https://datacatalog.worldbank.org/home

9. https://www.who.int/data/collections

10. http://www.healthdata.org/data-tools

11. https://www.worldvaluessurvey.org/WVSContents.jsp

Could well be that values influence whether a (rare) language is used or not

__Own research:__

https://statisticsanddata.org/the-most-spoken-languages-in-the-world-1900-2020-2/

for a first visual impression of the development over time

-> question 1: Which period do we intend to cover?

https://linguistics.stackexchange.com/questions/26508/where-can-i-find-the-historical-data-on-the-total-no-of-speakers-of-a-language

Bad prospects for us: "[...] I am afraid you will not find this data [...]"


https://en.wikipedia.org/wiki/Evolution_of_languages

If the answer to Q1 is: from the very beginning.


https://www.visualcapitalist.com/a-world-of-languages/

nice vis of  languages spoken today (including sources -- to be traced back)


https://www.infoplease.com/world/countries/languages-spoken-in-each-country-of-the-world

TSV

mapping country -> languages

### https://www.european-language-grid.eu/

-> https://www.european-language-grid.eu/about/publications/

-> https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Digital_economy_and_society

-> https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Digital_economy_and_society_statistics_-_households_and_individuals

-> https://ec.europa.eu/eurostat/web/digital-economy-and-society/data/main-tables

- Internet use by individuals (tin00028), Individuals using the internet for consulting wiki (tin00128) 		
- Digital skills / Individuals who have basic or above basic overall digital skills by sex (tepsr_sp410) 	

### Migration
https://ec.europa.eu/eurostat/web/migration-asylum/international-migration-citizenship:
 Overview of all datasets on international migration and citizenship datasets available in the database

_https://ec.europa.eu/eurostat/data/database_

- tps00176.tsv immigration
- tps00176.tsv emigration
- tps00001.tsv population per country
- tps00002.tsv population per country -- projection
- tps00157.tsv population w/o citizenship
- tps00024.tsv acquisition of citizenship


