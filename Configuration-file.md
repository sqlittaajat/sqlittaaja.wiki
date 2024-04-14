# How to create a configuration file
---
SQLittaaja uses [TOML (Tom's Obvious Minimal Language)](https://toml.io/en/) as its configuration file format.


The configuration file has to provide initialization data, the correct answer to the exercise, and the location path where student submissions to the exercise can be found.

---
## Configuration structure
> [!IMPORTANT]  
> Config file has to contain mandatory `[sections]` and `parameters` to run SQLittaaja.

The `[answer]` section must have an `initialize` parameter, and its value is the SQL script to initialize the database for the exercise.
All intended SQL create and insert statements are provided here, enclosed in triple quotes, like a Python multi-line docstring.

The `[answer]` section must also include an `exercise` parameter, its value contains the correct answer for the exercise, provided as a SQL query enclosed in triple quotes.

> You can use comments inside the triple quotes, following SQL comment notation: --for single line, /\*for multi-line*/

The `[exercise]` section must include a `path` parameter, specifying the directory path to the zip file containing student submissions as a string.

The `[check_options]` section includes an optional `threshold_pct` parameter. This controls the threshold value for similarity checks; if the similarity is below the threshold, it is not reported. Its value ranges between 0.0 and 1.0, representing a percentage (1.0 being 100%). If not provided, the default value is 0.9.

> [!TIP]
> Copy the example configuration file below and paste in your exercise data.

# Example configuration file

```toml
[answer]
# This is the initialization script for the database.
initialize = """
CREATE TABLE ...
INSERT INTO ...
"""

# This is the correct answer for the given exercise
# used to check student submissions against.
exercise = """
SELECT * FROM ...
"""

[exercise]
# This is the path to a ZIP-file for the student submissions.
path = "path/to/submissions.zip"

[check_options]
# This is the treshold value for similarity check.
treshold_pct = 0.9
```

> [!NOTE]
> Write more documentation about each section/value.