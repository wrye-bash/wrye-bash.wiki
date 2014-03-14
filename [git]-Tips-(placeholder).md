TODO git tips

- A [handy way](http://stackoverflow.com/a/785534/281545) to delete all `.pyc` files from the git-bash command line:

  `find . -name "*.pyc" -exec rm {} \;`

- [Github Secrets] (https://github.com/blog/967-github-secrets) No-Whitespace view is a useful thing to keep in mind if your pet-peev relates to whitespace. Just tack `?w=1` to the URL in github and have whitespace only diffs omitted from the view.

- [Show all changed files between two commits](http://stackoverflow.com/a/1552353/281545)

  `git diff --name-only SHA1 SHA2`

 [If you want also to see the status](http://stackoverflow.com/a/822859/281545) (modified, deleted, added)

  `git diff --name-status SHA1 SHA2`

- Sometimes (sometimes) line ending differences occur in the working tree that one can't stash, reset etc. Then (warning: ONLY if you know what you 're doing)

  ```
  git rm --cached -r .
  git reset --hard
  ```
  You may need to repeat - this usually works

- #####Recovering from a (mild) upstream rebase
