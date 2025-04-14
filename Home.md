Welcome to the python_folio_to_bursar_transfer wiki!

# Introduction

- [[FOLIO]] This document covers basic information for FOLIO that is required to be be in place prior to running these scripts.
- [[Data Processing]] Cover the order in wch the data is processed as the backend. This is helpful to better understand ho the merge, reformat and filter functions interact.

# .env Fields
- [[General Settings]]

# Config Files
The `jobs.yaml` is **required** to be in the config directory and is the main file that is used to control the system. This files is used to schedule what jobs will be ran by the system.
- [[Jobs]]

Config files are called by the jobs.yaml file based on the job settings. Each config file can be configured as follows:
- [[Config Files]]
    - [[Filters]]
    - [[Reformatting]]
    - [[Merging Data]]
    - [[Exporting]]
    - [[Connecters]]

# Deploying
- [[Deploying Docker]] This section covers how to deploy the code to a server and run it as a cron job.

# Data Samples
- [[Data Sample]]

# Utilities

## Utility Apps
There has been a number of small utility apps written to help with config testing, setup and pre data processing. More information can be found here:
- [[Utilities]]

## Logging
Logging has been added to the system to help with debugging and tracking the progress of the system. information on how to use the logging system can be found here:
- [[Logging]]


# Integrations

## Slack
The system can be integrated with Slack to send messages or attachments to a channel.
- [[Integrations/Slack]]
- [[Integrations/AWS]]
- [[Integrations/Microsoft 365]]

## S3
The system can be integrated with S3 to upload files to a bucket. This can be used with the script running as a Lamdba function or as a standalone system, either local or in a docker container.
- [[Get a S3 Token]]




# Know issues:
[[Know Limitations]]

# Development

## dev.py

A mirror of main.py has been provided to help with development. This script will allow you to set logging options as well logging types. Script options are:

- `-h` or `--help` - show help message and exit
- `-l` or `--log-level` - set the logging level. Options include:
    - `DEBUG` (default) - show all messages
    - `INFO` - show info messages and above
    - `WARNING` - show warning messages and above
    - `ERROR` - show error messages and above
    - `CRITICAL` - show critical messages and above
- `-t` or `--log-type` - set the logging type. Options include:
    - `console` (default) - log to console - can be used with `logdy` to view logs in a more readable format, or anouther log viewer.
    - `file` - log to thr file `debug.log`.

Example:
```bash
 python dev.py -l DEBUG -t console
```

## linting
[pylint](https://pypi.org/project/pylint/) is a tool to help with linting. It can be used to check the code for errors and style issues. This can be run using the following command:

```bash
pylint src/
```

[autopep8](https://pypi.org/project/autopep8/) is a tool to help with formatting. It can be used to format the code to conform to PEP 8 style guide. This can be run using the following command:

```bash
autopep8 --in-place --aggressive --aggressive --recursive src/
```

## Testing
[pytest](https://pypi.org/project/pytest/) is a tool to help with testing. It can be used to run the tests and check the code for errors. This can be run using the following command:

```bash
pytest
```

[[Development Notes]]

## Data Validation
[pydantic](https://pydantic-docs.helpmanual.io/) is a tool to help with data validation. It can be used to validate the data and check for errors. This can be run using the following command:

```bash