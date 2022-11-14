**gitlint no longer uses `sh` by default , this page is kept here for reference only**

This page documents why we are using [sh](https://github.com/amoffat/sh) over a proper git library implementation.

[Sh](https://github.com/amoffat/sh):
- Cons: No windows support (https://github.com/amoffat/sh/issues/231)

[GitPython](https://github.com/gitpython-developers/GitPython)
- Cons: Both Windows and Python 2.6 support on best-effort basis

[pygit](http://www.pygit2.org/)
- Cons: Python 2.6 support on best-effort basis
