# Changelog 2026-11-28: Pandas chapter

Results now match the R version (966 surveys, 82,178 salamanders).

## Bug fix

- `survey_date`: added `.dt.normalize()` to drop the time of day, like R's `as_date()`. Without it, surveys on the same day were split into several rows (2,629 instead of 966).

## Simplifications

- `case_when`: the first matching rule wins, so the `& ~str.contains(...)` exclusions aren't needed. The last rule `p.notna()` is the default, like R's `TRUE ~`.
- Rain: replaced `np.select` with `.replace({'T': '0.005', 'M': None}).astype('float64')`.
- `sum(min_count=1)` → `'sum'`, to match R's `sum(na.rm = TRUE)`.
- `prev_month_id` is `pd.col('month_id') - 1`, in the same `.assign()`.
- Merged each pipeline's `.assign()` calls into one. Removed column selections that weren't needed (`.filter(items=...)`, `.drop()`, `[[...]]`), and the repeated or unused imports.
- Added `assert len(final) == len(bss)`, like R's `stopifnot`.
