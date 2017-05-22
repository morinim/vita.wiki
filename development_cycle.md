# Introduction

This page details the rules that need to be followed when contributing code or documentation to the project.
The first requirement is that either you and/or your employer needs to sign the [individual](https://github.com/morinim/vita/blob/master/doc/dev/CLA.md) or corporate [contributor license agreement](insights/toc). Which one is needed depends on your particular case.

Only project members have commit rights to the repository. In order to become a project member, you need to do significant contributions first.

# One-off submission (for occasional contributors)

[Fork the repository and create a pull request](https://confluence.atlassian.com/display/BITBUCKET/Fork+a+Repo,+Compare+Code,+and+Create+a+Pull+Request).

A developer will then test the code.

You can also write a message to the [project owner][1] / active developers, ideally with a description what your patch does and why it's important (and the patch file as attachment!).

# Project members

We keep two branches: **default** for new features / functionality and **stable** for bug fixes and documentation improvements that don't pertain to new features.

Each time we make a bug fix in _stable_, we merge it into _default_, so _default_ is always a superset of _stable_.

## Applying bugfixes

Bug fixes should always be committed first to the _stable_ branch. This allows to get maximum advantage out of Mercurial's merge intelligence.

Example:

* A bug is found in the latest release

* Check out the 'stable' branch
```
    $ hg update stable
```

* Develop, test and commit a fix
```
      ## Working on a fix ##
    $ hg commit -m "Fixed bug 1234"
```

* Increment the bugfix version on _stable_
```
    $ hg tag v1.0.1
```

* Check out the _default_ branch
```
    $ hg update default
```

* Merge with the _stable_ branch, test again and commit
```
    $ hg merge stable
      ## Testing changes ##
    $ hg commit -m "Merge with stable"
```

It is not necessary to merge after every fix, but merging regularly reduces the number of merge conflicts and keeps branches more current. When _forward-porting_, most merges should be automatic.

Occasionally, fixes are committed on the _default_ branch before issues are discovered on the _stable_ branch. In this case, we need to first _backport_ change:
```
$ hg export 23485 > fix.patch
$ hg update stable
$ hg import fix.patch
  ## Testing changes ##
$ hg commit -m "Backporting fix 23485"
```

Backporting a patch is generally not as easy as forward-porting, due to the likelihood of new fixes being dependent on new features. Thus, we may need to handle [some patch rejects](http://mercurial.selenic.com/wiki/HandlingRejects) when backporting.

**DO NOT TRY MERGING THE _DEFAULT_ BRANCH INTO THE _STABLE_ TO BACKPORT A BUGFIX AS IT WILL ALSO MERGE IN ALL NEW FEATURES!**

## Non-bugfix development
All non-bugfix development is done on the _default_ branch.

When we're ready to release non-bugfix improvements to the general public, we merge _default_ into _stable_.
```
$ hg update stable
$ hg merge default
$ hg commit -m "Merge with default"
```

We tag the new release incrementing, as appropriate, the minor / major version of _stable_.
```
$ hg tag v1.1.1
```

---

# General guidelines for code commit

* **Commit and push early**. Do not delay pushing out your changes. The sooner that we see your code, the sooner we can spot problems, offer suggestions, and help you.

* **Make small, logically coherent commits**. Each commit should be one coherent (though, perhaps incomplete) piece of work. For example, a single commit might add a new class with a rough outline of its public methods, perhaps with a bunch of inlined TODO comments. You do not want to mix many kinds of changes into one commit.

* **Strive to commit code that compiles**. Code that does not compile is difficult to review. However, it is okay if sometimes your code does not compile.

* **Include meaningful commit messages**. Always include a commit message that explains as many of the changes you have introduced as possible. Someone will review your code, and it is much easier to interpret a commit if the commit includes a high level rationale for the changes. An example message is short and to the point (see also [Writing Good Changeset Comments](http://mercurial.selenic.com/wiki/ChangeSetComments)).

    Don't end the summary line with a period - it's a title and titles don't end with a period. Always leave the second line blank. Line break the commit message (to make the commit message readable without having to scroll horizontally).

* **Please prefix all commit summaries with one (or more) of the following tags**. This should help others to easily classify the commits into meaningful categories:
    * `[FIX]` bug fix;
    * `[ADD]` new feature or extended functionality;
    * `[DOC]` for all kinds of documentation-only related commits;
    * `[REF]` refactoring that doesn't include any changes in features;
    * `[FMT]` formatting only (spacing...);
    * `[TEST]` related to test code only.

    These tags are always the first thing in the commit message and are followed by a brief description and/or the issue-id from the issue tracking system, if it exists.

    `enforce-message.py` in the `tools/` directory contains hooks to check commit messages for adherence to commit message rules (see comments in the file for further details).

* **Do not mix formatting changes with code changes**. Some diff tools are sensitive to whitespaces, which makes it difficult to compare files that are formatted differently. For example, every line might be highlighted as changed/new, even though the code is identical. Make two separate commits, one to change the code formatting (i.e. how the code looks) and another to make changes to the code.

    When you commit formatting changes add the prefix `[FMT]` to the commit message:

    ```
    hg commit -m "[FMT] Removed some whitespace"
    ```

    Messages with this keyword could then be ignored when generating change logs.

    As a remainder you can compare two revisions `r1` and `r2` and ignore whitespaces with:

    ```
    $ hg diff -w -r r1:r2
    ```

* **Give the issue number** preceded by a number/pound/hash sign (#) if the change you are committing relates to an issue. This convention is interpreted by the commit log to provide a link back to the issue (and [much more](https://confluence.atlassian.com/display/BITBUCKET/Resolve+issues+automatically+when+users+push+code)).

---

# References

* [Standard Branching](http://mercurial.selenic.com/wiki/StandardBranching)
* [Working Practice](http://mercurial.selenic.com/wiki/CvsLikePractice)
* [Mercurial Workflows (Steve Losh)](http://stevelosh.com/blog/2010/05/mercurial-workflows-stable-default/)
* [Software versioning](http://en.wikipedia.org/wiki/Software_versioning)
* [Commits classification into categories](http://stackoverflow.com/a/8741447)


---

# Wiki updates

Wikis can be updated by members directly. Non-members need to send their wanted changes to the [project owner][1].

[1]: https://bitbucket.org/morinim/