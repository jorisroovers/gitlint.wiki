# 0.9.0 Release (Future) #
- Rules for different attributes of the the commit message: author, date, etc
- Specify the commit id of the commit to lint, e.g. ```--commit {SHA-hash}```, also see https://github.com/jorisroovers/gitlint/issues/14
- Python 3.6 support
- Make rule-id's case-insensitive
- Ignore revert commits

# 0.8.0 Release (In progress) #
- Refactor/rethink rule class hierarchy (also take into account new classes: MetaRule, UserDefinedRule) **[DONE]**
- User defined rules **[DONE]**
- Proper unicode support **[IN PROGRESS]**
- Important bugfixes **[IN PROGRESS]**
- Package build tests
- Pylint coverage on all python versions + part of testing in travis **[DONE]**
- Print rules and their options as part of debug mode **[DONE]**
- Dependency package bump to latest versions **[DONE]**
- Configuration normalization: Configuration "engine" needs a rewrite to properly deal with all use-cases. **[DONE]**
- Test for different line-rule targets

# 0.7.0 Release
- Developer convenience:
    - Integration tests **[DONE]**
- Bugfixes:
  - Support for Attlassian SourceTree **[DONE]**
  - Hook fix: remove -e option from read **[DONE]**
  - Print commit message on abort (or allow to edit) **[DONE]**
- Support for python 2.6 **[DONE]**
- Ignore merge commits **[DONE]**
- Documentation:
   - link to asciinema demo of gitlint on gitlint github page **[DONE]**
   - mention .gitlint config on the doc homepage and reference the Configuration page (that page is currently not referenced from the docs homepage) **[DONE]**
   - gitlint generate-config on the Configuration documentation page **[DONE]**


# 0.6.0 Release
- color output for commit hook **[DONE]**
- Work on a different git repo than the current directory: ```--target``` parameter. **[DONE]**
  - Take the ```--target``` parameter into account for ```--install-hook``` and ```--uninstall-hook``` options
  - Change the error message when the target directory is not a git repo depending on whether it's the current dir or not
- Generate a .gitlint config file: ```--generate-config``` **[DONE]**
- ```--config``` parameter should only accept files, currently also accepts directories **[DONE]**
  - Update ASCII CINEMA with latest version **[DONE]**
- Add line to docs indicating that docs only apply to latest version on pypi **[DONE]**
- Add python 2.7-3.4,3.5 badge on github page **[DONE]**


#Future

- More rules: 
    - Checkbox rules: Developers must add a line to the end of the commit specifying that they've considered
      a number of aspects when committing the code. E.g.: ```gitlint-checks: tests, documentation```.
      This can be useful as a reminder if developers often submit code without updating the documentation or tests.
    - Checking for Signed-Off-By lines: https://git.eclipse.org/r/Documentation/user-signedoffby.html
    - max-lines-change: Maximum lines of change in a single commit (-1 = unlimited)
    - Custom user specified rules. E.g. gitlint picking up any rule classes specified in ```GITLINT_PATH``` env variable.
        - We would need to ensure that the rule names don't collide with the existing names. Also, rule id's would probably all need to start with e.g. 'U' from 'user-defined-rule'.
- More rule options:
    - title-must-not-contain-word: case sensitive match
    - title-trailing-punctuation: define punctuation
    - int options should have min and max allowed values (this can be especially useful for when we implement user defined rules)
- Ignore revert commits
- Have a set of "contrib" rules: rules that are user-contributed and/or are not useful for everyone. These are disabled by default and need to be explicitly enabled (e.g.: Sign-Off-By).
- Rule improvements:
    - body-changed-file-mention: list all files/directories that need to be mentioned as part of the violation
    - body-changed-file-mention: distinction between change file and directory in output
- Git hooks:
    - appending to an existing hook (after user confirmation)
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
    - Allow ```target``` to be set as part of gitlint config
    - Improve parsing of messages that are piped into gitlint. Currently we can't extract author name, author email, date, etc from that email
    - pypy support 
    - reimplement commit-msg hook in gitlint instead of doing the logic in bash (advantages: more easily unit test, more cross platform and cross shell, easier to use more complex logic in python).