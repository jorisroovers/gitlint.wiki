```sh
export HATCH_INDEX_USER=<username>
export HATCH_INDEX_AUTH=<password>
cd gitlint-core
hatch clean
hatch build
hatch publish -r test
```

Published at: https://test.pypi.org/project/gitlint-core/#history