### Workflow overview

1. First, create a "codebook" object in R from data and, optionally, metadata.
2. Then, use this to write an Excel workbook to disk with codebook and summary info using `cb_write()`.
3. In many cases, may do this in a single pipeline, `data |> cb_create() |> cb_write(path)`.
4. However, the codebook object can also be used to create other objects in R, such as transformed data (`cb_get_data()`) and summaries (`cb_summarize_*()`).

### Creating codebooks

1. In simplest case, use `cb_create()` with "basic" dataframe.
   - \*\*\* make a simpler example dataframe for this
   - simple eg code
2. Other options - probably show *very* briefly, then link to separate vignette for each:
   - Use `cb_create()` with user-supplied metadata (link to vignette).
   - Use `cb_create_redcap()` with data and metadata exported from REDCap (link to vignette).
   - Use `cb_create_spss()` with SPSS data imported using haven (link to vignette).

### User-supplied metadata (maybe probably in separate vignette?)
   - by default, `cb_create()` expects columns `"name"` with variable names, `"label"` with variable labels, and `"val_labels"` with value labels.
   - however, only `"name"` is required.
   - alternate names in `metadata` can be specified using `.name`, `.var_label`, and `.val_labels` arg. (or you can just change the names in `metadata`.)
   - value labels should be a single string per variable; specify separators
   - can keep additional columns from metadata by passing to `...`

### What about these next two sections -- do they get repeated in all three specific vignettes, or just included here?
   - maybe should have a *very* basic demo of all 4 methods of `cb_create()` in this vignette, and link to other vignettes for more details, just so it doesn't feel quite so fragmented?

### Missing values

Adapt subsection on missing values from `cb_create()`

### Handling long / repetitive variable labels

1. `.split_var_labels` argument

...