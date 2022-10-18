The requirements have been split up into two files.

This is to separate packages that are necessary for the pre-commit. This allows for much faster Github actions, as we do not need to install **rasa** to run the pre-commit checks.