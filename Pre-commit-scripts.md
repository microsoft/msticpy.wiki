Avoid a bunch of build-time errors by running pre-commit before commiting.

For more info, see the https://[pre-commit](https://pre-commit.com/).com/ documentation

You need to install pre-commit
```bash
pip install pre-commit
```

Then run pre-commit install in the repo
```
pre-commit install
```

Every commit will now run the pre-commit checks.
In some cases (black and isort) the re-formatted files will be written back to your changes, so you just need to re-add the updated files.
In other cases you'll get a report of linting errors that you need to fix.

One pre-commit task that should generate an updated requirements-all.txt doesn't seem to do that so you'll need to add any packages from requirements or setup.py to requirements-all.txt.

[View current msticpy pre-commit tasks yaml](https://github.com/microsoft/msticpy/blob/v2.2.0/.pre-commit-config.yaml)
