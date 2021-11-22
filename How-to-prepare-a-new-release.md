# Step-by-step preparation

1. Make sure that the master branch passes all CI/CD checks.

2. Increment the EOS version in ``configure.ac``. The version reads ``X.Y.Z``.
Minor releases should increment ``Z``. Releases that change the API should increment ``Y``.
We stick to ``0.Y.Z`` for the time being.
**Commit** your change, with the commit message ``[eos] Version X.Y.Z``, e.g. using
```
git commit -m "[eos] Version X.Y.Z"
```

3. Tag the commit as ``vX.Y.Z``; note the leading ``v``! You can use the command
```
git tag vX.Y.Z HEAD
```

4. Push the commit and tag directly to the ``master`` branch using these commands:
```
git push REMOTE vX.Y.Z
git push REMOTE vX.Y.Z:master
```
where ``REMOTE`` stands in for your name of the Github repository (typically ``origin``, ``eos`` or ``gh``).

5. Create a release on Github via [Draft a new release](https://github.com/eos/eos/releases/new).
The title should read:
```
EOS Version X.Y.Z
```

The description should read:
```
I have just released version X.Y.Z, which you can find [here](https://github.com/eos/eos/releases/tag/vX.Y.Z).

Changes since version X'.Y'.Z' include:

 - changing SOMEFEATURE to do SOMETHING ELSE
 - adding NEWFEATURE to achieve SOMETHING
 - fixing THINGS
[all changes in the gerund]

Contributors of these changes are:

 - ...
[list of authors, complete names, in alphabetical order of their last names]
```

The list of authors can be obtained using
```
git log --pretty=format:%an OLDTAG..NEWTAG | sort -u
```
where ``OLDTAG`` is the previous version's tag and ``NEWTAG`` is the new version's tag. Both tags are in the format ``vX.Y.Z``.

6. Check that a new release has been (automatically) submitted to [Zenodo](https://zenodo.org/)

7. Check that the source tarball and wheels have been uploaded to [PyPI](https://pypi.org/search/?q=eoshep)

8. Check that the Debian packages have been uploaded to [packagecloud](https://packagecloud.io/eos/eos)