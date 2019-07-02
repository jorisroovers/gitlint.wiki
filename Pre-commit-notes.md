To install/try it with gitlint:
```sh
tools/create-test-repo.sh
virtualenv .venv && source .venv/bin/activate
pip install pre-commit
echo "\
-   repo: https://github.com/jorisroovers/gitlint
    rev:  master
    hooks:
    -   id: gitlint
" > .pre-commit-config.yaml && cat .pre-commit-config.yaml
pre-commit install
