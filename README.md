# Hello World - my first Git repository

## Check Yourself

1. Small commits make changes easier to understand, track, and undo.

2. A remote repository allows us to store and share our project on GitHub.

3. The main branch stays unchanged if the new branch is deleted without merging.

4. Jupyter notebooks contain code, outputs, and metadata, which makes merge conflicts more common.


## Lab Session 2 — Check Yourself Answers
1. If I run `pip freeze` without activating the virtual environment first, it dumps the packages from my global/base Python environment instead of just the project's `.venv`. That adds unrelated libraries to `requirements.txt` and makes rebuilding the environment unreliable on another machine.
2. `pyproject.toml` keeps a version range (like `>=3.1.2,<4.0.0`) for the dependencies I allow, while `poetry.lock` and `requirements.txt` lock down the exact versions that were actually installed (and `poetry.lock` also tracks sub-dependencies). The range stops before the next major version so a new release doesn't introduce breaking changes.
3. For a small bug fix in `greet`, I'd bump the version to `0.1.1`—changing the patch number—because it fixes the issue without adding new features or breaking how callers already use it.
