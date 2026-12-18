# border-tech-lexisnexis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joshuawangia/border-tech-lexisnexis/blob/main/border_technology_lexisnexis.ipynb)

A Colab notebook that searches the LexisNexis Web Services API for news about border technology (biometrics, surveillance, drones, walls and fences, automated border processing, maritime systems) and saves the results as a spreadsheet.

It runs one global query instead of one query per country and year. The search terms are split into 8 chunks to stay under the API's query length limit, each chunk is paged through date windows from 1990 to 2025, and results are deduplicated across chunks. Countries are tagged after the fact from the text, and `Language` is kept as a column so results can be split by language.

## Running it

1. You need LexisNexis Web Services API access through your institution. This repo holds no credentials.
2. Open the notebook in Google Colab with the badge above.
3. Add two Colab Secrets with notebook access turned on: `LEXISNEXIS_CLIENT_ID` and `LEXISNEXIS_CLIENT_SECRET`. Outside Colab, set them as environment variables instead.
4. Run sections 0 to 3, then the quick live test in section 3b. If it reports no problems, run the rest. Output goes to `lexisnexis_border_tech_global/` (in your Drive if it is mounted). A manifest lets an interrupted run resume where it stopped.

To search one language, add an entry to `PASSES` in the settings cell, in the same form as the commented-out English pass. To change the search, edit `BORDER_TECH_QUERY_TERMS`.

## What not to commit

Never commit API keys or downloaded article text. `.gitignore` already excludes the output folder, `.env` and data files.

Part of the Borders and Boundaries project at Perry World House, University of Pennsylvania.
