# LogLens

LogLens is a Python command line which counts records in CSV log files. This program is designed for undergraduates in computer studies and technical interns who have knowledge about CSV files and command lines, but are new to LogLens.

LogLens allows you to:

- Count all records in a CSV log file.
- Count records by particular log level: `INFO`, `WARN`, or `ERROR`.

LogLens runs on your local computer without changing or uploading any files. It does not repair log files or diagnose system failures.

## Requirements

- Python 3.10 or newer.
- A CSV log file (sample file) included in this repository.

LogLens uses only the Python standard library. No additional packages are required.

## getting started

1. Download and extract the files from this GitHub repository.
2. In a terminal window, change the directory to the root of the repository (the one which contains `loglens.py`).
3. Execute the following command to calculate the number of ERROR records in the sample CSV file:

```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

If your system requires `python3` or `py` for launching Python scripts, use these commands instead of `python`.

Detailed installation instructions can be found in the [Installation and Usage Guide](docs/INSTALL.md).

## CSV input format

Your CSV file must contain the following column headers:

| Column | Description |
| --- | --- |
| `timestamp` | The time of the recorded event. |
| `level` | The log level: `INFO`, `WARN` or `ERROR`. |
| `message` | A description of the recorded event. |

Log levels should be specified in all capital letters.

For an example of the necessary format, check out the [sample CSV file](data/sample_logs.csv).

## Command line options

| Option | Requirement | Description |
| --- | --- | --- |
| `--file` | Required | Specifies the path to the CSV file. |
| `--level` | Optional | Filters records by `INFO`, `WARN`, or `ERROR`. |
| `--help` | Optional | Displays available command-line options. |

If `--level` is not provided, LogLens counts all records in the CSV file.

## Getting help

If you encounter any issues, check the troubleshooting section in the [Installation and Usage Guide](docs/INSTALL.md#5-troubleshooting).

In case the issue persists, open an issue in this GitHub repository with a description of the issue and the command used along with the error message.

Do not publish any private or sensitive logs. In case an example is required, provide a sanitized CSV file containing non sensitive information.
