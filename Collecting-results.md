Collection stage: retrieve experimental results from raw logs.

### Directories and files

* `config.py`: custom collection rules go here
* `core/collect.py`: defines `collect` function which takes user-defined rules as an argument (`parsed_data` from `config.py`) and uses them to parse logs, line by line. Also, contains a small set of convenient parsing functions, e.g., `get_float_from_string`. 

### Rules


