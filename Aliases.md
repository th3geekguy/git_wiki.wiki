```shell

## edit git aliases
alias = config --global -e

## edit the just committed message
amend = commit -a --amend

## show branches verbosely
bb = branch -vv 

## branch list
bl = branch --list

## show commits on $2 that are not in $1
cdiff = "!f() { git cherry -v --abbrev $1 $2; }; f"

## shorthand for config list
cl = config --list    clg = config --global --list

## shorthand for checkout
co = checkout

## shorthand for checkout new branch
cob = checkout -b

## diff between branches but only lists filenames
difff = "!f() { git diff --name-only $1; }; f"

## discards all changes on branch, committed and uncommitted
discard = checkout -- .

## shorthand for grep
g = grep --break --heading --line-number

## deletes branches locally that have already been merged to the local except master, staging and sprint)
gut = "!git branch --merged | egrep -v \"(^\\*|master|staging|sprint)\" | xargs git branch -d"

## shorthand for diff tool
meld = "!sh -c 'git difftool --tool=meld --dir-diff $1' -"

## show unpushed branches
orphans = "!git branch -vv | cut -c 3- | awk '$3 !~/\\[/ { print $1 }'"

## pull shorthand
pl = pull

## pull a branch without checking it out
pr = "!f() { git fetch origin $1:$1; }; f"

## re-apply a saved stash by index
retrieve = "!sh -c 'git stash apply stash@{$1}' -"

## re-apply a saved stash by index shorthand
sa = "!sh -c 'git stash apply stash@{$1}' -"

## stash list
sl = stash list

## creates a branch from a stash
sob = "!f() { git stash; git stash branch $1 }; f"

## shorthand for stash save
ss = stash save

## gets rid of commit but not working changes
uncommit = reset HEAD^

## gets rid of commit but not working changes
undo = reset HEAD~1 --mixed

## quietly (-q) unstage a file
unstage = "!sh -c 'git reset -q $1' -"
```