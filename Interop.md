The Rust local server accepts the following arguments:
- `-u`, `--user`: Users data file path
- `-s`, `--slot`: Time slots data file path
- `-t`, `--task`: Tasks data file path
- `-o`, `--output`: Path to send generated schedule to

Each argument has a default if excluded, and a default file will be automatically generated if the path does not exist (an error will occur if the path DOES exist, but cannot be used).

Use the `--help` argument for the most up-to-date information on usage.