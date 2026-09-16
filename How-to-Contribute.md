Submitting additional functionality for and fixing errors within EOS involves the same process.

 0. Make sure you have a Github account, and fork your own copy of the [EOS](https://github.com/eos/eos) repository.
 1. Setup your system to support Python3 virtual environments:

```
# make sure your system's package manager installed pip3!
pip3 install --user virtualenvwrapper
# setup your shell for virtualenv
```

 2. Create a local repository that connects to your own fork. For that, run the following commands but Replace ```SOME_CONVENIENT_DIRECTORY``` and ```YOUR_USER_NAME``` with the path to a convenient directory and your user name, respectively.

```
cd SOME_CONVENIENT_DIRECTORY
git clone -o gh -b master https://github.com/YOUR_USER_NAME/eos eos
cd eos
```

 3. Select a meaningful branch name ```BRANCH``` (i.e. do not literally use BRANCH!). If you are resolving an existing issue, e.g. issue #141, using ```issue141``` would be a good choice. For new contributions, try to be concise and short. Create the new branch with the master branch as its base, create a new worktree, and change directory into the new worktree:

```
git branch BRANCH master
git worktree add ../BRANCH BRANCH
cd ../BRANCH
```

 4. Create a new virtual environment with the same name as your branch name (```BRANCH```). If you are going to modify EOS's Python interface, you must install the requisite Python modules into this environment:

```
mkvirtualenv BRANCH
workon BRANCH # if has not automatically been activated by the call to mkvirtualenv
pip3 install matplotlib numpy scipy pyyaml dynesty argcomplete pre-commit gitlint
```

 5. Setup, configure, build EOS, and make sure that it passes all checks:

```
./autogen.bash
./configure --prefix=$WORKON_HOME/BRANCH
make -j
make check -j
```

6. Setup the pre-commit and gitlint hooks:

```
pre-commit install --install-hooks
gitlink install-hook
```

 7. Change EOS as you see fit, and commit your changes. Make sure that your commits are logically separated. For example, if you are adding several new constraints, please create one commit per constraint or logically connected group of constraints. Each commit must individually pass all checks. Prefix your commit message with ```[COMPONENT]```, where component identifies a component of the EOS software:
 - for commits dominantly affecting the documentation or the ```doc/``` directory, use ```[doc]```;
 - for commits dominantly affecting the examples in the ```examples/``` directory, use ```[examples]```;
 - for commits dominantly affecting the Pyton interface or the ```python/``` directory, use ```[python]```;
 - for commits dominantly affecting one of the physics library in the ```eos/XYZ``` directory, use ```[XYZ]```;
 - for commits dominantly affecting the build scripts, ```.gitgnore```, ```.mailmap```, etc., use ```[infra]```;
 - for commits dominantly affecting the Github Actions workflows, use ```[github]```;
 - for commits affecting more than one component, use ```[eos]```.

Use an expressive but concise commit message in the present tense imperative (```[COMPONENT] Add foo based on [ABC-2004]``` rather than ```[COMPONENT] Added foo based on [ABC-2004]```).

 8. If your changes are significant and/or user-facing, please add a summary to `Changelog.md`. (This might be easiest to do once the PR has been pushed and discussed.)

 9. Push your changes from your local branch ```BRANCH``` to your Github (``gh``) remote's branch ```BRANCH```:

```
git push gh BRANCH
```

 10. Navigate to the [EOS pull requests](https://github.com/eos/eos/pulls) and create a new pull request. Select ```compare across forks``` and select your personal fork and your branch ```BRANCH```. Create the pull request.

 11. As part of the pull request process, the EOS developers will review your changes. Expect that we will request that you adjust your commits. To do that, ``git rebase -i`` or *interactive rebasing* is the tool of choice. Once you have adjusted the commits in your ```BRANCH```, you can force-push your updated branch to your Github remote repository:
```
git push --force gh BRANCH
```
The ongoing pull request will be updated. This process can now be iterated until everybody is happy with your commits and we merge the pull request into the ``master`` branch.