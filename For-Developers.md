# How we develop.

* **Issue first**. Initiating any modification to the code should typically involve creating an issue. This encompasses bug reports, inquiries, or requests for additional features.
* **Pull request** (PR) is the response to an issue. We often make PRs that target the `main` branch. In the PR description, we write `fixes #NN` where #NN corresponds to the issue ID this PR aims to fix.
* **Pre-commit hooks** are used to improve the quality of the code. Please apply them before making a PR. See more in the [corresponding section](#enable-pre-commit-hooks)



# Enable pre-commit hooks.

To enable pre-commit hooks, please do the following steps:
1. Make sure you are in the root folder of the repository.
2. Install ppafm with its development dependencies:
```bash
$ pip install .[dev]
````
3. Install pre-commit:
```bash
$ pre-commit install.
```

Once this is done, any time you run `git commit` - the pre-commit hooks will run automatically, acting on the files with staged changes.

**Pre-commit configuration** can be found in the [`.pre-commint-config.yaml`](https://github.com/Probe-Particle/ppafm/blob/main/.pre-commit-config.yaml) file in the root folder of the repository.

_Not recommended_
If for some reason, you don't want to run pre-commit, you can add the `--no-verify` option: `git commit --no-verify`. However, we intend to merge PRs that pass the pre-commit checks. This policy will get more strict with time.
