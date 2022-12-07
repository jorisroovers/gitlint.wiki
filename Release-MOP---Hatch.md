```sh
export HATCH_INDEX_USER=<username>
export HATCH_INDEX_AUTH=<password>
cd gitlint-core
hatch clean
hatch build
hatch publish -r test
```

Published at: https://test.pypi.org/project/gitlint-core/#history

# Post-release Testing
Trying it out:
```sh
pip install --no-cache -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple gitlint-core[trusted-deps]==0.19.0.dev1
```

```sh
hatch env remove qa
hatch run qa:integration-tests # This must fail since no gitlint installed
hatch run qa:pip install --no-cache -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple gitlint-core[trusted-deps]==0.19.0.dev1
hatch run qa:integration-tests
```
