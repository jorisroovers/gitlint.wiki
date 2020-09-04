NOTE: There's a bunch of ideas under the [Future](#Future) section at the bottom of this page. I tend to change my mind on these things on-the-fly as I'm working, so if you have a particular interest in one of these items, it's best to [open an issue](https://github.com/jorisroovers/gitlint/issues).

# 0.14.0 (Future) #
- [x] Re-implement the git commit message hook in Python. Solves #94, makes for easier testing, supporting different shells and just better in general
- [ ] #126: Ignore Line rule 
- [ ] #113: Allow multiple instances of the same rule
- [ ] #138: Min-title-length rule
- [x] Example of using LOG in user-defined rules, maybe give rules a LOG property by default (implemented in `gitlint.rules.Rule`)
- [ ] Respect git config `core.editor` for commit msg editing instead of only falling back to `vim` if `$EDITOR` isn't set
- [ ] gitlint GH action
- [x] assertRaisesRegex not working as expected, look into it!
- [x] userdefined configuration rules
- [ ] Consider using MyPy type checking
- [ ] Consider adding the BranchNamingConventions example as a built-in or contrib rule
- [ ] Bump dependencies
- [x] Debug: 
   - [x] log all git commands
   - [x] log gitlint.util.DEFAULT_ENCODING
- [x] Add `is_py2` utility method/variable for checking python2 to `gitlint.utils` and use it everywhere where we perform the check
- [ ] Unit Tests: add equality tests for `LintConfig`
- [ ] Unit Tests: fix running on Windows
- [ ] Attempt to fix coveralls.io integration with Github Actions (see https://github.com/jorisroovers/gitlint/blob/master/.github/workflows/checks.yml#L51-L60)

# 0.13.0 (2020-02-25) #
- [x] Release it!
- [x] Revert commits #99
- [x] Python 3.8 support
- [x] Determine git branches: #108
- [x] Make LocalGitContext which does on-demand loading+caching of the git context, similar to how GitCommit does it. This would allow for efficient fetching additional information from the current local git repo like: current active branch, git config values, and more. The `git_commentchar` function is actually an existing example that would fit this use-case
- [x] Fix staged files: #105
- [x] Consider using black for formatting -> decided not to for now, don't 100% like the defaults (should document this better, since it's likely this will be revisited)
- [x] Refactor rules out of the LintConfig -> RuleCollection?
- [x] Tests Cleanup
- [x] Doc updates (better document sample config)
- [x] Docker image for users
- [x] Explore github marketplace, use GH actions
- [x] General Code Cleanup
- [x] Fix debug output: branches, changed_files
- [x] Fix gitcontext (in)equality tests + extend equality check to include new attributes

# 0.12.0 Release (2019-07-15) #

- [x] Drop python 3.3 support
- [ ] ~[Ascii cinema gif](https://github.com/jorisroovers/gitlint/wiki/svg-term-cli)~
- [x] Add pypy3 support
- [x] Github issue templates
- [x] git_commentchar -> does it need support for target dir? #59,#70
- [x] Test and merge #89, close #87
- [x] Add link to docs in CLI help/debug
- [ ] Move test running to docker
   - [Being evaluated](https://github.com/jorisroovers/gitlint/commit/6fb567b2238f87abe3c032fafd804d2bb7227e10), might be slower for development
- [x] Replace all instances of abspath with realpath, remove hardcoded forward slashes (for future windows compatibility)
- [x] Add Contrib Rule for ConventionalCommits #84
- [x] Update (test) dependencies (incl PyPy version)
- [x] Have a set of "contrib" rules: rules that are user-contributed and/or are not useful for everyone. These are disabled by default and need to be explicitly enabled (e.g.: Sign-Off-By).
- [x] Docs for contrib rules
- [x] Git worktree fix #68
- [x] Update docs: typo fixes, pre-commit clarifications (#86), ...

# 0.9.0 Release #
- More debug statements **[DONE]**
- Rules for different attributes of the the commit message: author **[DONE]**
- Fix remaining bugs related to --commits **[DONE]**
- In https://github.com/jorisroovers/gitlint/blob/master/gitlint/git.py, we need to create a GitCommand context handler that can uniformly deal with exception handling for all git command execution **[DONE]**

# 0.8.2 Release #
- Unit and integration tests for ```--commits``` **[DONE]**
- Logger that logs info when ```--debug``` is enabled **[DONE]**

# 0.8.1
- Python 3.6 support **[DONE]**
- Specify the commit id of the commit to lint, e.g. ```--commits {revspec}```, also see https://github.com/jorisroovers/gitlint/issues/14 **[DONE]**

# 0.8.0
- Refactor/rethink rule class hierarchy (also take into account new classes: MetaRule, UserDefinedRule) **[DONE]**
[x] User defined rules **[DONE]**
[x] Proper unicode support **[DONE]**
[x] Important bugfixes **[DONE]**
[x] Package build tests **[DONE]**
[x] Pylint coverage on all python versions + part of testing in travis **[DONE]**
[x] Print rules and their options as part of debug mode **[DONE]**
[x] Dependency package bump to latest versions **[DONE]**
[x] Configuration normalization: Configuration "engine" needs a rewrite to properly deal with all use-cases. **[DONE]**

# 0.7.0
- Developer convenience:
    - Integration tests **[DONE]**
- Bugfixes:
  [x] Support for Attlassian SourceTree **[DONE]**
  - Hook fix: remove -e option from read **[DONE]**
  - Print commit message on abort (or allow to edit) **[DONE]**
- Support for python 2.6 **[DONE]**
- Ignore merge commits **[DONE]**
- Documentation:
   - link to asciinema demo of gitlint on gitlint github page **[DONE]**
   - mention .gitlint config on the doc homepage and reference the Configuration page (that page is currently not referenced from the docs homepage) **[DONE]**
   - gitlint generate-config on the Configuration documentation page **[DONE]**


# 0.6.0
[x] color output for commit hook **[DONE]**
- Work on a different git repo than the current directory: ```--target``` parameter. **[DONE]**
  - Take the ```--target``` parameter into account for ```--install-hook``` and ```--uninstall-hook``` options
  - Change the error message when the target directory is not a git repo depending on whether it's the current dir or not
- Generate a .gitlint config file: ```--generate-config``` **[DONE]**
- ```--config``` parameter should only accept files, currently also accepts directories **[DONE]**
  - Update ASCII CINEMA with latest version **[DONE]**
- Add line to docs indicating that docs only apply to latest version on pypi **[DONE]**
- Add python 2.7-3.4,3.5 badge on github page **[DONE]**


# Future ideas

- Consider converting run_tests.sh to https://github.com/pyinvoke/invoke
- Rules for different attributes of the the commit message: date, etc
- Consider using https://docusaurus.io/en/
- Documentation on how to integrate with Travis
- Determine dev versions based on git-sha
- Ignore revert commits (maybe)
- Expected files based on yaml (that also check exit_code in test_cli)
- Migrate to Azure pipelines?
- Log extra output in tests (especially useful to log result.output in test_cli.py)

- More rules: 
    - Checkbox rules: Developers must add a line to the end of the commit specifying that they've considered
      a number of aspects when committing the code. E.g.: ```gitlint-checks: tests, documentation```.
      This can be useful as a reminder if developers often submit code without updating the documentation or tests.
    - max-lines-change: Maximum lines of change in a single commit (-1 = unlimited)
    - Config rules: rules that check values of ```git config``` commands
    - Author rules: Disallowed user names (empty, whitespace, nobody, etc)
    - Allowed branches: enforce things like git-flow
- More rule options:
    - title-must-not-contain-word: case sensitive match
    - title-trailing-punctuation: define punctuation
    - int options should have min and max allowed values (this can be especially useful for when we implement user defined rules)
- Rule improvements:
    - body-changed-file-mention: list all files/directories that need to be mentioned as part of the violation
    - body-changed-file-mention: distinction between change file and directory in output
- Git hooks:
    - appending to an existing hook (after user confirmation)
    - refactor hook to pure python (useful for testing, better cross shell and platform support)
- Reporting:
    - ```--summary``` option: print out a summary at the end. Contains: number/type or errors
    - ```--count``` option: only print out the number of violations
    - ```--report```: html report
    - INFO report: After linting, gitlint optionally prints some stats (e.g.: This is Joris' 10th commit, totalling 300 lines of change).
     -> this can be implemented using a ```ReportingRule```.
- Configuration
   - Support ```gitlint-config``` in git commit messages to set any config
   - Allow additional config to be set by ```GITLINT_CONFIG``` environment variable. This allows config to be set that is system/user specific.
- Misc:
    - Extra verbose mode (vvvv): add links to rule violations with more details
    - Improve parsing of messages that are piped into gitlint. Currently we can't extract author name, author email, date, etc from that email
    - reimplement commit-msg hook in gitlint instead of doing the logic in bash (advantages: more easily unit test, more cross platform and cross shell, easier to use more complex logic in python).
- Autocorrect messages
- user defined ignore rules
