```sh
# No quotes for echo on windows
echo WIP: test | gitlint
echo WIP: test | gitlint --ignore T2
echo WIP: test | gitlint -c general.ignore=B6,T5 
echo WIP: test | gitlint --ignore-stdin --debug

# Doesn't seem to print correctly
echo WIP: tëst | gitlint

# Seems to work
gitlint --debug --commits "3ee281^..3ee281"

# Print author name (contains unicodes): gives problems
git log -1 --pretty=%an  "3ee281^..3ee281" | gitlint --debug

# Add file, stage changes, see if gitlint picks the changed file up in debug output
echo foo > foo.txt
git add foo.txt
git status
echo foobar | gitlint --debug --staged

# 
gitlint generate-config


```





