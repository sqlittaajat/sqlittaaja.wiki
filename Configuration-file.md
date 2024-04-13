# Example configuration file

```toml
[answer]
# This is the initialization script for the database.
initialize = """
CREATE TABLE ...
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
# If not provided, default is set to 0.9 (90%)
treshold_pct = 0.9
```

> [!NOTE]
> Write more documentation about each section/value.