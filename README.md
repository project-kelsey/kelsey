# Kelsey

A standing forecast of one question: will clinical AI have its *thalidomide moment* by December 2028? That means one serious case of patient harm linked to AI that makes national news in the United States, is investigated by an authority, and forces institutions to respond.

It is built only from public sources, and every score, source, and formula is shown.

## What is here

- `index.html`: the front page, with the question, the estimate in plain words, and why the project exists.
- `forecast.html`: the full forecast, with every score, its reason, the method, its limits, and the sources.
- `data/`: the same content, ready to reuse. Conditions and sources carry the number shown on the pages and the code used in the project's own register.
  - `scores.csv`: each condition, its score, the reason, and the sources behind it.
  - `readings.csv`: the estimate at each reading, to one decimal, with its low and high values. All readings are calculated for the current end of the forecast.
  - `sources.csv`: every source, with its link, the conditions it bears on, and a note.
  - `kelsey.json`: all of the above in one file, with the dates to watch.
- `img/`: the photographs on the front page, credited there.

## How the number is made

- Ten conditions are scored in five steps, from 0 to 1. A higher score raises the estimate.
- **Safeguards** is the average of conditions 1 to 6: how weak the safeguards are. **Witnesses** is the average of conditions 7 to 10: how many outside witnesses are at work.
- The estimate for 24 months is `low + (high − low) × safeguards × witnesses`.
  - `low` is 7.5% and `high` is 70%: the midpoints of two extreme cases (5 to 10% and 60 to 80%), written before the first reading.
  - Once fewer than 24 months are left, the result is scaled down at a constant monthly rate.
- An AI model, Claude, searches public sources and sets the scores, under written rules that the author approves.
- A case that meets the first three of six criteria is an *alert*. A case that meets all six is a *moment*. `forecast.html` defines them.

## Status

Kelsey began on November 16, 2026, and finished its trial period on December 17, 2026. It reads its sources twice a week, on Mondays and Thursdays. The method may still change, and `forecast.html` lists the changes to its rules.

## Discuss it

To question a score or suggest a source, open an [issue](https://github.com/project-kelsey/kelsey/issues), with a source if you can. Without a GitHub account, write to [kelsey.forecast@gmail.com](mailto:kelsey.forecast@gmail.com). Please leave out anything that could identify a patient.

## Author

Camilo Erazo makes Kelsey, with extensive use of AI; the front page says [who did what](https://project-kelsey.github.io/kelsey/#ai). The method, the scores, and the sources are open for anyone to check.

## Name

Named for Frances Oldham Kelsey. In 1960, newly hired at the FDA, she was given the application to sell thalidomide in the United States. She withheld approval, and she kept withholding it under pressure from the company. On August 7, 1962, President Kennedy gave her the President's Award for Distinguished Federal Civilian Service.

## License

- **Text, scores, and compiled data:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
- **Code:** MIT. See [LICENSE-CODE](LICENSE-CODE).
- Linked sources, quoted passages, and the photographs in `img/` are not covered by either license.
