# Principles

- Work on different branches
- Create PR for content to merge (assign reviewers!)
- Use multiple lab notebooks (belong to individuals) [1]
- Use one deliverable notebooks (belong to team) [1]
- Content added to deliverable notebook should always happen via PR.
- Use Markdown for text files.

# Questions

- How does the digital presence vary in different European languages? 
- Is there a correlation between the presence of digital tools and the level of endangerment of a language?
- Can the level of endangerment be predicted based only upon digital presence?
- How do the trends of internet usage and number of L2 speakers change over time? Do these factors correlate with the level of endangerment of a language?

# Division of tasks

- Alexander:
  - official & minority languages
  - output: index=lang, cols=[official language, minority, %(?), country]
- Anton:
  - internet usage pro language
  - 1990-2017
  - output: index: lang code & year, cols=[number of internet users, country(?)]
- Evelyn: 
  - prepare data for native tongues & foreign languages
  - 1987-2012
  - output: index: year, cols=[mother tongue, learned languages, population data] 
  - probably separate table for population
- Eszter:
  - endangered languages, 2010 
  - number of wikipedia pages
  - NLP tools exist: spellchecker, Google Translate, parser...
  - output: index: lang, cols=[wiki size, nlp tools yes/no]
  - output: lang name to lang code

# Milestone

- 21.12: first versions of dataframes with basic analysis
- 22.12: meeting: findings of dataframes, next steps
- 14.01: ready models
- 20.01: final version & submission

# Resources

[1] https://www.datacamp.com/community/tutorials/tutorial-jupyter-notebook