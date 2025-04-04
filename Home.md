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

# Deploying
- [[Deploying]] This section covers how to deploy the code to a server and run it as a cron job.

# Data Samples
- [[Data Sample]]

# Utilities
- [[Utilities]]
- [[Logging]]
- [[Testing]]

# Know issues:
[[Know Limitations]]

# Integrations
- [[Slack Integration]]
- [[Get a S3 Token]]

