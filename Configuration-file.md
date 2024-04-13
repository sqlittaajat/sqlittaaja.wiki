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
```

> [!NOTE]
> Write more documentation about each section/value.