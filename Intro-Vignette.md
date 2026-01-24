### Workflow overview

1. First, create a "codebook" object in R from data and, optionally, metadata.
2. Then, use this to write an Excel workbook to disk with codebook and summary info using `cb_write()`.
3. In many cases, may do this in a single pipeline, `data |> cb_create() |> cb_write(path)`.
4. However, the codebook object can also be used to create other objects in R, such as transformed data (`cb_get_data()`) and summaries (`cb_summarize_*()`).

### Creating codebooks

1. In simplest case, use `cb_create()` with "basic" dataframe.
2. Use `cb_create()` with metadata.
   - Can use `cb_create()` args to specify columns in metadata, separators for value labels...
3. Make separate short vignettes for SPSS and RedCAP data and reference / link to them here

### Missing values

Adapt subsection on missing values from `cb_create()`

### Handling long / repetitive variable labels

1. `.split_var_labels` argument

...