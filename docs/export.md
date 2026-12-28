# Exporting records

`export.py` converts a JSON file containing a list of records into a CSV or JSON file.

## Requirements

- Python 3.

## Usage

```
python export.py <input> <output> [--format {csv,json}]
```

| Argument | Required | Description |
|---|---|---|
| `input` | Yes | JSON file containing a list of records. |
| `output` | Yes | Destination file. The file is overwritten. |
| `--format` | No | `csv` (default) or `json`. |

### Examples

Export to CSV:

```
python export.py records.json out.csv
```

Export to JSON:

```
python export.py records.json out.json --format json
```

## Output

After a successful run, the tool prints the number of rows written, for example:

```
Exported 3 row(s) to out.csv
```

- **CSV:** The first row is a header built from the keys of the first record. Each record is written as one row.
- **JSON:** A list of records, written with two-space indentation.
- **Empty input:** If the input list is empty, the output file is created empty and the tool reports 0 rows.

## Errors

- An unsupported `--format` value is rejected by the command-line parser.
