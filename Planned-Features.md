## To implement:
#### ◾ option to group numeric summaries in rows rather than columns
- probably with ability to specify different grouping vars for rows and columns
- probably don't bother implementing for categorical / text
- if I do both of these though, the API gets confusing... 
  - e.g., could have separate args for `group_by_cols` and `group_by_rows`, but groups on categorical tab would still all be in cols even if specified in `group_by_rows`
  - I guess I could keep main `group_by` arg, then add like a `group_by_rows_numeric` to specify which variables to put in rows...
  - could expose more specific options for grouping in numeric vs. categorical/text summaries... but would still need to have intuitive default behavior
- maybe option to include "total" / "overall" row 
  - and for that matter total/overall column

#### ◾ add note that numeric summaries exclude missing values

#### ◾ alternative labeling for "user missings"
- options for overview tab:
  - "special codes" or "special values"
  - "sentinel codes / values"
  - "reserve codes"
  - "consistency codes"
- options for summary tabs:
  - "excluded" rather than "missing"
- probably implement as an optional alternative to "user missings" language

#### ◾ add (optional?) sheet showing
- call or argument values used
- package info and links
- could split these up: include package info / links in overview page header or footer, and option to include tab with argument values

#### ◾ summaries for datetimes etc
- ie, dates, datetimes, difftimes / hms
- will have most or all of the same summary stats as numeric
    - maybe omit M / SD, or make secondary or optional
- formatted display e.g., 

   | Var | Median | MAD |
   | --- | ------ | --- |
   | Date | 2025-07-01 | 14.8 days |
   | datetime | 2025-09-15 2:28:31 PM CDT | 18.4 weeks |
   | difftime | 9.35 minutes | 1.98 minutes |
   | hms | 12:01:22 PM CDT | 4.5 hours |

- default to largest applicable unit (sec, min, hr, day, week, year), maybe with option to specify a unit instead?

#### ◾ allow user to specify stats to include in numeric summaries
- would want to expose functions for range, skew, kurtosis etc
- for skew and kurtosis:
  - could re-export from moments package; however moments is GPL so would have to switch license
  - probably just do my own implementation as they're pretty straightforward

#### ◾ implement `.rmv_html` and `.rmv_line_breaks` for `cb_create_spss`

#### ◾ move lesser-used options into `.options` arg and/or global options

#### ◾ really ought to add some tests
- could be just high-level tests to start - e.g., run `cb_create*()`, `cb_summarize_*()` and compare to saved expected outputs
  - for `cb_write()`, could split `cb_write_codebook()` into separate codebook prep and save-to-disk functions; the former would return an openxlsx2 object which could be tested against
  - although this would only really work for like refactors or some bug fixes; new features would by definition change these outputs...

#### ◾ specify variables to omit from summaries

## To consider:
#### ◾ option to display detailed missing value info for numeric summaries

#### ◾ Stata support

#### ◾ detailed missing option for grouped summaries

#### ◾ grouped summary for text

#### ◾ other ways of specifying metadata
- e.g., options to directly pass vectors, and/or helper functions to make metadata dataframe

#### ◾ option to include missing vals in metadata

#### ◾ add option to add rather than overwrite user missings
 
#### ◾ sparklines

#### ◾ make it so `.val_labs_sep1` and `.val_labs_sep1` can just take fixed strings without needing to escape regex specials

#### ◾ refactor internal functions to use quoted variable names instead of quosures where this would reduce complexity
- I feel like in many cases I'm converting to and from quosures multiple times... 
- may be easier to turn tidy selection to character vector of var names once at higher level, then work with that thereafter

#### ◾ option to make checkbox variables logical for REDCap data

## SPSS extension
#### ◾ expose option to specify user missings
- originally the idea was that the user would instead specify these in SPSS; however SPSS only allows 3 distinct missing values, or else a range which doesn't work for string variables
