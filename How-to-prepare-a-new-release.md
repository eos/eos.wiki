# Step-by-step preparation

1. Make sure that the ``release`` branch passes all CI/CD checks (mind that PR checks and ``release`` branch checks are not exactly the same).

2. Check that all the figures are correctly rendered in the documentation, since we have no way of automating this test.

3. Increment the EOS version in ``configure.ac`` **and** in the Changelog.md. The version reads ``X.Y.Z``.
Minor releases should increment ``Z``. Releases that change the API should increment ``Y``.
We stick to ``1.Y.Z`` for the time being.
**Commit** your change, with the commit message ``[eos] Version X.Y.Z``, e.g. using
```
git commit -m "[eos] Version X.Y.Z"
```
Push it to the Github repository. You can use a PR if you prefer, but **do not tag** the commit yet.

4. Create a release on Github via [Draft a new release](https://github.com/eos/eos/releases/new).
Create a new tag for the current master branch and use ``vX.Y.Z`` for the tag; note the leading ``v``!
Make it the latest release by ticking the appropriate box.
The title of the new release should read:
```
EOS Version X.Y.Z
```

The description should read:
```
We have just released version X.Y.Z, which you can find [here](https://github.com/eos/eos/releases/tag/vX.Y.Z).

There have been XXX commits since version OLD, which can be inspected [here](https://github.com/eos/eos/compare/vOLD...vX.Y.Z).
The changes include

 - changing SOMEFEATURE to do SOMETHING ELSE (A.N. Author)
 - adding NEWFEATURE to achieve SOMETHING (N. Other-Author)
 - fixing issue #123 (O. Ther-Author)
[all changes in the gerund]

Contributors of these commits are:
 - ...
[list of authors, complete names, in alphabetical order of their last names]
```

The list of authors can be obtained using
```
git log --pretty=format:%aN OLDTAG.. | sort -u
```
where ``OLDTAG`` is the previous version's tag in the format ``vX.Y.Z``.

5. Add the new version on [eos.github.io](https://github.com/eos/eos.github.io/tree/master/_posts) so that it appears on the website (could be automatized)

6. Check that a new release has been (automatically) submitted to [Zenodo](https://zenodo.org/search?q=EOS%3A%20A%20Software%20for%20Flavor%20Physics%20Phenomenology&l=list&p=1&s=10&sort=bestmatch)

7. Check that the source tarball and wheels have been uploaded to [PyPI](https://pypi.org/search/?q=eoshep)

8. Check that the Debian packages have been uploaded to [packagecloud](https://packagecloud.io/eos/eos)

**Important**: make sure that the tests of the new release are completed before adding anything to the master branch! Otherwise you will cancel the tests and the new release will not be deployed...