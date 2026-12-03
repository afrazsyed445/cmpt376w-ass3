# LogLens: Installation and Usage Guide

This guide provides instructions for setting up installing LogLens, executing it with the sample CSV file, running it with your own log files, and troubleshooting any issues.

For an overview of LogLens and its functionality, read the [README](../README.md).

## 1. Prerequisites

To begin using LogLens, ensure that you have:

- Python 3.10 or newer.
- Access to a terminal window.
- The project files from the GitHub repository.

LogLens requires nothing beyond the Python standard library. There is no need for any additional packages.

The examples in this guide use `python`. If your system uses `python3` or `py` instead of `python`, substitute it accordingly.

LogLens processes log files locally. It does not upload, transmit or modify the input CSV file.

## 2. Download the project files

1. Open the GitHub repository.
2. Select **Code**, then **Download ZIP**.
3. Unzip the downloaded ZIP file.
4. Launch a terminal window.
5. Use the `cd` command to change directory into the unzipped project directory.

Make sure you are in the repository root before running LogLens. This is the folder containing `loglens.py`, `README.md`, and the `data` and `docs` folders.

## 3. Execute LogLens using the sample file

The repository includes a [sample CSV file](../data/sample_logs.csv) that you can use to become familiar with LogLens.

### Total count of records

Run from the repository root:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

The output above means that the sample CSV file has six log records.

### Count records by log level

To count only records with the `ERROR` log level, execute:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

This means that there are two log records in the sample file that have the `ERROR` log level.

`--file` is a mandatory argument and `--level` is optional. Supported log levels are `INFO`, `WARN`, and `ERROR`.

## 4. Use your own CSV file

### Prepare the CSV file

Ensure that your CSV file contains the following column names:

- `timestamp`
- `level`
- `message`

The column names must be exact, and log levels must be capitalized as `INFO`, `WARN` or `ERROR`.

For more information about the file format, see the [sample CSV file](../data/sample_logs.csv).

### Run LogLens

Execute the following command from the repository root:

```bash
python loglens.py --file "path/to/your-log.csv"
```

Replace `path/to/your-log.csv` with the path to your CSV file.

If you want to count only the records with a particular log level, include the `--level` argument:

```bash
python loglens.py --file "path/to/your-log.csv" --level ERROR
```

You do not have to place your CSV file inside the project folder, you just have to provide the right path to it.

### View available options

Use the following command to see the available options:

```bash
python loglens.py --help
```

## 5. Troubleshooting

| Problem | Possible cause | Solution |
| --- | --- | --- |
| Python command is not recognized. | Python is unavailable or uses a different launcher. | Ensure Python 3.10 or newer is installed and try `python3` or `py` instead of `python`. |
| Python cannot find `loglens.py`. |  The terminal is not in the repository root.  | Navigate to the folder with `loglens.py`. |
| `File not found` | Incorrect path to the specified CSV file. | Verify the filename and path provided with `--file`. |
| `Cannot read file` | File cannot be opened due to insufficient rights. | Ensure you have access rights to read the CSV file. |
| Missing CSV columns | One or more mandatory headers are absent or misspelled. | Verify that `timestamp`, `level`, and `message` headers are available in the file. |
| Missing `--file` argument | The required file argument was missing. | Include `--file` followed by CSV file path. |
| Invalid log level | Unavailable log level provided or misspelled. | Use either `INFO`, `WARN` or `ERROR` in uppercase. |

## 6. Getting help

In case the problem persists after following the troubleshooting instructions, open an issue in the GitHub repository.

The following information should be included:

- Short description of the problem.
- Python version.
- Command you have run.
- Relevant error message.

Do not include any private details when submitting an issue. Attachments like logs should not be used because of sensitive data. In case an example is needed, use a small sanitized CSV file with non sensitive values.
