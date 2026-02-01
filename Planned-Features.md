## To implement:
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

#### ◾ option to summarize user missing values for numeric variables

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
#### ◾ Move some arguments from `cb_create()` to `cb_write()`.
- Move arguments that control how information is displayed to `cb_write()`, leaving only arguments that control how information is read from the dataset / metadata in `cb_create()`.
- So `.split_var_labels`, `.include_types`, `.include_r_classes`, and `.user_missing_col` should be moved to `cb_write()`.

#### ◾ option to display detailed missing value info for numeric summaries

#### ◾ wrapper around `cb_create() |> cb_write()`

#### ◾ Stata support

#### ◾ detailed missing option for grouped summaries

#### ◾ option to include “total” / “overall” column (or rows) for grouped summaries 

#### ◾ grouped summary for text

#### ◾ option for grouped rows for categorical (+/- text) summaries

#### ◾ other ways of specifying metadata
- e.g., options to directly pass vectors, and/or helper functions to make metadata dataframe

#### ◾ option to include missing vals in metadata

#### ◾ add option to add rather than overwrite user missings
 
#### ◾ sparklines

#### ◾ refactor construction and use of lookups
- currently lookups are created in `cb_add_lookups()`, but sorted in later functions such as `cb_label_data()` and `cb_add_val_labels_col()`
  - could they be sorted at time of creation?
- lookups are "reconciled" with missing values in `cb_reconcile_missing_labels()`, called in `cb_label_data()`; the "reconciled" values are used in labelling data, but not saved back to lookup attributes
  - could/should the "reconciled" values be saved to the lookup attributes?
  - could this happen at time of creation?
- `cb_summarize_categorical_impl()` uses `val_labs <- attr(cb, "vals_by_label")` and `user_missings <- labelled::na_values(data)`, then does tries to combine / reconcile these (starting at `for (nm in names(val_labs))`)
  - is this duplicating what `cb_reconcile_missing_labels()` and `cb_label_data()` have already done?
  - could `cb_summarize_categorical_impl()` instead use `val_labs <- labelled::val_labels(data)` and `user_missings <- labelled::na_values(data)` to take advantage of this?
  - I tried just changing these two lines and it didn't work as expected, but worth more investigation

#### ◾ add note that numeric summaries exclude missing values

#### ◾ add (optional?) sheet showing
- call or argument values used
- package info and links
- could split these up: include package info / links in overview page header or footer, and option to include tab with argument values

#### ◾ make it so `.val_labs_sep1` and `.val_labs_sep1` can just take fixed strings without needing to escape regex specials

#### ◾ option to make checkbox variables logical for REDCap data

## SPSS extension
#### ◾ expose option to specify user missings
- originally the idea was that the user would instead specify these in SPSS; however SPSS only allows 3 distinct missing values, or else a range which doesn't work for string variables

## Implemented

#### ◾ ~~refactor internal functions to use quoted variable names instead of quosures where this would reduce complexity~~
- done for summary and write functions, not create functions

#### ◾ ~~option to group numeric summaries in rows rather than columns~~

#### ◾ ~~alternative labeling for "user missings"~~
- ~~options for overview tab:~~
  - ~~"special codes" or "special values"~~
  - ~~"sentinel codes / values"~~
  - ~~"reserve codes"~~
  - ~~"consistency codes"~~
- ~~options for summary tabs:~~
  - ~~"excluded" rather than "missing"~~
  - ~~probably implement as an optional alternative to "user missings" language~~
