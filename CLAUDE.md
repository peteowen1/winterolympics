# CLAUDE.md

The `winterolympics` package normalizes athlete-event medal probability data for the Milan-Cortina 2026 Winter Olympics: it maps event-name variants to a canonical list of 116 events and enforces probability constraints. `AGENTS.md` (written for other coding agents) holds style, commit and PR conventions; read it for those.

Commands: `devtools::load_all()`, `devtools::document()`, `devtools::test()`, `devtools::check()`; `Rscript inst/scripts/clean_and_check.R` (canonicalized tables plus diagnostics CSVs); `Rscript analysis/clean_medal_probabilities.R` (validate the source file, write clean/detailed outputs).

## Data gotchas

- The raw source `olympics2026_athlete_medal_probabilities.csv` ships CamelCase headers (`Event,AthleteTeam,Country,Prob_Gold,Prob_Silver,Prob_Bronze,Notes`). `read_source_db()` runs `janitor::clean_names()`, so everything downstream is snake_case. Seeing CamelCase in the raw CSV is expected. The one exception in package output is `canonical_events()`, which returns `Sport`, `EventName`, `Event_full`.
- Probabilities must be numeric in [0, 1]; per-event sums for each medal type must not exceed 1.0 (proportional auto-scaling if they do, which keeps rankings); missing counts as 0. Not every source has all 116 events; missing ones go in the diagnostics.
- When updating athlete probabilities, base them on current-season World Cup/Championship results, not only past Olympics, add a `notes` entry for the context (e.g. "2025 World Champion"), and check each event's sums stay at or under 1.0.
- All test data uses snake_case columns. Analysis scripts stay short, use package functions rather than redefining logic, and avoid `cat()` logging.
