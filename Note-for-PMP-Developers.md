# Note for PMP Developers

- PMP uses Github Action for its CI process. 
- `pre-commit` checks were included for the CI process
  - [`isort`](https://pycqa.github.io/isort/) for sorting import statements, and 
  - [`flake8`](https://flake8.pycqa.org/en/latest/) and [`black`](https://black.readthedocs.io/en/stable/) for python code styling.
- To run `pre-commit` in your local branch: `pre-commit run --all-files`