# How we develop.

* **Issue first**. Initiating any modification to the code should typically involve creating an issue. This encompasses bug reports, inquiries, or requests for additional features.
* **Pull request** (PR) is the response to an issue. We often make PRs that target the `main` branch. In the PR description, we write `fixes #NN` where #NN corresponds to the issue ID this PR aims to fix.
* **Pre-commit hooks** are used to improve the quality of the code. Please apply them before making a PR. See more in the [corresponding section](#enable-pre-commit-hooks)
* **Test-Driven Development (TDD)**. We first write a test that defines the desired behaviour of the code and then write code that passes that test. See more in the [corresponding section](#test-driven-development-tdd).



# Enable pre-commit hooks

To enable pre-commit hooks, please do the following steps:
1. Make sure you are in the root folder of the repository.
2. Install ppafm with its development dependencies:
```bash
$ pip install -e .[dev]
````
Note the `-e` option that makes the installation editable: the installed `ppafm` package will read its files from the repository so that if the files are modified, the changes are reflected also in the installed package immediately.

3. Install pre-commit:
```bash
$ pre-commit install.
```

Once this is done, any time you run `git commit` - the pre-commit hooks will run automatically, acting on the files with staged changes.

**Pre-commit configuration** can be found in the [`.pre-commint-config.yaml`](https://github.com/Probe-Particle/ppafm/blob/main/.pre-commit-config.yaml) file in the root folder of the repository.

_Not recommended_
If for some reason, you don't want to run pre-commit, you can add the `--no-verify` option: `git commit --no-verify`. However, we intend to merge PRs that pass the pre-commit checks. This policy will get more strict with time.


# Make a new release

Here are the necessary steps to make a new `ppafm` release:

1. Switch to the `main` branch and make sure you have it up-to-date: `$ git checkout main && git pull`
2. Make a new branch e.g. `release/0.3.1`: `$ git checkout -b release/0.3.1`
3. Increment `__version__` in `ppafm/version.py`.
3. Commit the changes with the `Release 0.3.1` commit message: `$ git commit -m "Release 0.3.1"`.
4. Push the changes to GitHub. `$ git push` (_this will fail, but `git` will suggest the right command_).
5. Create a PR from the `release/0.3.1` to the `main` branch.
6. Once the tests are passed and the PR is approved, merge it (use squash-merge).
7. Go to the command line and pull the `main` branch (locally, on your machine): `$ git checkout main && git pull`.
8. Delete the `release/0.3.1` branch locally: `$ git branch -d release/0.3.1`.
9. Make a new annotated tag: `git tag -a v0.3.1`. Suggested commit message: `Release v0.3.1`.
10. Push the new tag to GitHub: `git push --tags`.
11. Create a [new release on GitHub](https://github.com/Probe-Particle/ppafm/releases/new).
12. Remove an old `dist` folder and create a new one: `$ rm -rf dist && python -m build`.
13. Upload the package to [test.pypi.org](https://test.pypi.org/project/ppafm/) to make sure everything is as expected: `$ twine upload --repository-url https://test.pypi.org/legacy/ dist/ppafm-*.tar.gz`
14. Upload the package to [pypi.org](https://pypi.org/project/ppafm/): `$ twine upload dist/ppafm-*.tar.gz`


# Test-Driven Development (TDD)

TDD typically involves the following steps:

1. Write a test that fails since the code is not written yet.
2. Write a minimal code that makes the test succeed.
3. Improve the quality of the code with better design and maintainability.

# C++ extension compilation

Normally the C++ extensions are compiled once during the build of the pip package. However, during development it is often required to compile the C++ extensions continually after each modification. To help with this, ppafm offers the environment variable `PPAFM_RECOMPILE`, which when set to any non-empty value will make the C++ code recompile every time the extensions are imported. You could, e.g., set the variable in the beginning of a script, export `PPAFM_RECOMPILE=1`, or on a per run basis, `PPAFM_RECOMPILE=1 ./run.sh`.