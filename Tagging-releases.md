To list the tags for the branch type:

* git tag

To tag a release from the command-line firstly ensure your local repo is at the release branch tip. Type:

* git tag -a TAGNAME
* git push origin TAGNAME

The first command creates the tag locally and the second propagates it to the remote repo.

If things don't go well then one of the following will help:

* git tag --delete TAGNAME
* git tag -f TAGNAME

The former removes the tag locally. You then need to re-issue and push the tag. The latter overwrites the tag at the latest commit so therefore is only useful if nothing has been pushed since the introduction of the tag.
