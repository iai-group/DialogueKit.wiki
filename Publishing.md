## Automatic publishing

*DialogueKit* is automatically published to TestPyPi and PyPi when a new release is created.
The package is published only if tests pass.

Please refer to the action `Deploy` for more details.

## Publish package manually

*DialogueKit* can be manually published using the following instructions: 

  * Build

    ```shell
    python -m build
    ```

    This will create a *wheel* and a *tar* for publishing under dist/*

  * Test publishing

    ```shell
    python -m twine upload --repository testpypi dist/*
    ```

    Publishes to test-pypi.

  * Create a testing conda environment

    ```shell
    conda create --name dk_test python=3.11
    conda activate dk_test
    ```

    ```shell
    pip install 'rasa>=3.0.8'
    pip install pytest
    pip install -i https://test.pypi.org/simple/ dialoguekit
    ```

    This will install dialoguekit from test-pypi.
    Using this environment run the tests in the main repository.

  * Publish to PyPI

    ```shell
    python -m twine upload --repository pypi dist/*
    ```

    This will publish the new build to PyPI.
