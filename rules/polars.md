# Polars Standards

Polars-specific guidance for data management: lazy pipelines, expressions, categorical
columns, and file formats.

This rule applies to research Python projects that use `polars` (`import polars as pl`)
for reading, cleaning, merging, and aggregating data. Analysis code that needs pandas
(regressions, tables, figures) stays under `pandas.md`.

## Apply When

- The code imports `polars`, commonly as `import polars as pl`.
- The task reads, cleans, reshapes, joins, or aggregates tabular data in a pipeline
  stage, or ports pandas data-management code to Polars.
- The task concerns Parquet files or the boundary between Polars and pandas.

## Lazy By Default

- Build every pipeline as `pl.scan_*` → expressions → `sink_*` (or one final
  `.collect()`). Use `pl.read_*` and `pl.DataFrame` only for small inputs (lookup
  tables, test data) or where a step needs materialized data.
- Functions take and return `pl.LazyFrame`. Do not call `.collect()` inside helpers;
  collect once, at the task boundary, if the result must be in memory.
- Prefer `sink_parquet` for results larger than memory; it streams batches to disk.
  Use `.collect(engine="streaming")` when a materialized frame is needed from a large
  scan.
- Pass the columns and filters through the scan and let the optimizer push them down.
  Do not hand-roll batching over rows or record batches when a lazy query suffices.
- Inspect a plan with `.explain()` when a query is slow or uses more memory than
  expected.

## Expressions, Not Loops

- Express every transformation as a `pl.Expr`: `pl.col`, `pl.when().then().otherwise()`,
  `.over()`, `.cum_sum()`, `.shift()`, `.str.*`, `.dt.*`, `.list.*`.
- Never use `map_elements`, `map_rows`, `iter_rows`, or Python row loops; they run
  Python per row and defeat the optimizer. If no expression exists, use a `map_batches`
  over a whole column or stay in expressions with a join against a lookup table.
- Build a reusable transformation as a function that takes a column name or expression
  and returns an expression, and test it on a small `pl.DataFrame`.
- Prefer one `select` of named expressions over many chained `with_columns` calls for
  the final column set, and `with_columns` for derived variables that read other
  columns. Name every expression with `.alias()`.
- Use `.over(...)` for group-wise values that stay row-aligned instead of a group-by
  followed by a join back.

## Order And Nulls

- Group-bys and `unique` do not preserve row order. Pass `maintain_order=True` to
  `group_by(...)`, `unique(...)`, and `pivot` when the order matters, or sort
  explicitly on a full key afterwards. Parallel and streaming execution give no row
  order guarantee either, so sort before comparing or writing ordered output.
- Polars separates `null` (missing) from `NaN` (a float value). Missing data is `null`;
  test with `is_null()` / `fill_null()`, not `is_nan()`. Convert `NaN` from external
  float sources to `null` once, at the boundary, with `.fill_nan(None)`.
- Joins with missing keys: `null` keys do not match unless `nulls_equal=True` is set.
  State the join type (`how=`) and keys explicitly, and `validate=` the expected
  cardinality (`"1:1"`, `"m:1"`).
- An integer column that gains missing values after a join stays integer with `null`s
  (no float upcast, unlike pandas). Cast explicitly when a dtype is required.

## Dtypes And Categories

- Use `pl.Enum([...])` for categories with a fixed, known set of values (and an order
  where one exists); use `pl.Categorical` only when the set is open-ended.
- Cast strings to the categorical dtype once, in the cleaning step, and keep the
  category list in a named constant next to the cleaning code.
- Use `pl.Date` / `pl.Datetime` for dates, `pl.Int32` / `pl.Float64` etc. explicitly for
  numbers, and `strict=True` casts so bad values fail loudly. Read raw text as
  `pl.String` and parse in expressions rather than relying on schema inference.
- Pass `schema_overrides=` or `schema=` when reading CSV; do not rely on inference over
  a sample of rows.

## File Formats

- Use Parquet for base data, final datasets, and files shared with others
  (`scan_parquet`, `sink_parquet`, `write_parquet`). It keeps dtypes, including `Enum`
  and `Categorical`, and supports column and row-group pushdown.
- Use CSV or Excel only to read raw inputs. Do not write CSV for intermediate data.
- Name Parquet files `*.parquet`. Pandas code reads them with
  `pd.read_parquet(path, columns=...)`.

## Pandas Boundary

- Convert with `.to_pandas()` only at the point where pandas-only code starts
  (statistics, regressions, tables, plotting) and only on data that is already reduced
  to what that code needs. Never convert in the middle of a Polars pipeline.
- Prefer `pd.read_parquet` on a Parquet file written by Polars over passing a frame
  through memory, so the pandas side reads only the columns it uses.
- Check the dtypes after the conversion: `Enum` / `Categorical` become pandas
  `category`, `null` becomes `NaN` or `<NA>` depending on the dtype, and `pl.String`
  becomes a pandas string dtype.

## NumPy And Scikit-Learn Boundary

- Convert to NumPy only at the boundary of a library that requires arrays
  (`DataFrame.to_numpy()`, `Series.to_numpy()`), and convert results back with an
  explicit schema.
- Keep the conversion inside the pure helper that calls the library, not in tasks.

## Testing

- Test each expression helper on a small `pl.DataFrame` with assertions from
  `polars.testing.assert_frame_equal` / `assert_series_equal`; state `check_dtype` and
  `check_row_order` explicitly.
- Test a ported pipeline stage against the output of the pandas stage it replaces with
  counts only: row counts, nulls per column, sums, and distinct counts. Check null vs
  `NaN`, row order, and integer vs float dtypes after joins with missing values
  explicitly.
- Do not keep the pandas version of a ported stage and its tests next to the Polars
  version.

## Common Pitfalls

- `pl.col("a") == None` does not test for missing values; use `.is_null()`.
- Comparing a column with `null` yields `null`, and a `null` filter condition drops the
  row; use `.fill_null(False)` where rows with missing values must be kept.
- `sort` is not stable by default; pass `maintain_order=True` for ties that matter.
- `LazyFrame` has no `shape` or `len`; collect a count with `.select(pl.len())`.
- Polars follows the installed version's API (`polars` 1.x); check the current
  documentation before using options not listed here.

## Agent Behavior

- Default to lazy expressions and Parquet; do not write pandas-style code in Polars.
- When a project-local instruction names another format or API (for example a Feather
  I/O convention), follow the local instruction and state the conflict with this rule
  in the summary instead of silently overriding either.
- When translating pandas code, replace index-based logic with explicit key columns;
  Polars has no index.
- Do not introduce pandas into a Polars data-management stage; pandas belongs to the
  analysis code that reads the Parquet output.
- Do not add Polars to a project that has no Polars dependency without asking.
