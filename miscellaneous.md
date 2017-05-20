# How to find the changeset that introduced a bug

It often happens that you realize that something is broken and that it has been broken for a while. With ` hg bisect `, you can figure out exactly when it became broken. When you know that, it is often much easier to fix the problem.

It works like this. You start by marking the current revision as bad since it contains the bug:

```
$ hg bisect --bad
```

You then jump back in history to a point where you hope the bug is not present:

```
$ hg update -r -100
89 files updated, 0 files merged, 30 files removed, 0 files unresolved
```

You have to test your software at this revision and if the bug is not present, then you can mark it as good:

```
$ hg bisect --good
Testing changeset 11964:79bd860b8eb7 (81 changesets remaining, ~6 tests)
36 files updated, 0 files merged, 22 files removed, 0 files unresolved
```

When you marked it as good, Mercurial updated your working copy to a place roughly in the middle between the good and bad changesets. You now have to test this changeset and mark it good/bad.

```
$ hg bisect --good
Testing changeset 11985:81edef14922e (41 changesets remaining, ~5 tests)
23 files updated, 0 files merged, 26 files removed, 0 files unresolved
```

Continue like this until Mercurial has narrowed the search down to a single changeset:

```
$ hg bisect --bad
Testing changeset 11975:21884b433c51 (20 changesets remaining, ~4 tests)
18 files updated, 0 files merged, 8 files removed, 0 files unresolved
$ hg bisect --good
Testing changeset 11980:c443e95d295b (10 changesets remaining, ~3 tests)
5 files updated, 0 files merged, 10 files removed, 0 files unresolved
$ hg bisect --good
Testing changeset 11982:56d9b73487ff (5 changesets remaining, ~2 tests)
2 files updated, 0 files merged, 4 files removed, 0 files unresolved
$ hg bisect --bad
Testing changeset 11981:518b90d66fad (2 changesets remaining, ~1 tests)
2 files updated, 0 files merged, 1 files removed, 0 files unresolved
$ hg bisect --bad
The first bad revision is:
changeset:   11981:518b90d66fad
user:        Pradeepkumar Gayam <in3xes@gmail.com>
date:        Wed Aug 18 05:55:56 2010 +0530
summary:     tests: unify test-merge8
```

You still have to do the debugging yourself, but using hg bisect saves you from keeping track of which changesets you have already tested and which you still need to test.

When you're finished using the `hg bisect` command in a repository, you can use the `hg bisect --reset` command to drop the information it was using to drive your search.

(thanks to [Martin Geisler](http://stackoverflow.com/users/110204/martin-geisler))

# How to use static analysis tools

## Cppcheck

[Cppcheck](http://cppcheck.sourceforge.net/) is a static analysis tool for C/C++ code. Unlike C/C++ compilers and many other analysis tools it does not detect syntax errors in the code. Cppcheck primarily detects the types of bugs that the compilers normally do not detect.

```
make check_cppcheck 2>&1 | less
```

## Cpplint

[Cpplint](https://github.com/google/styleguide/tree/gh-pages/cpplint) is a checker to make sure a C++ file follows Google's C++ style guide.

```
make check_cpplint 2>&1 | less
```

Note that we follow just a few of Google's recommendations.

## Debug vs Release in CMAKE

It's generally best to do an *out of source* build. From the `vita/src` directory:

```
mkdir release
cd release
cmake -DCMAKE_BUILD_TYPE=Release ..
make
```

and for Debug:

```
mkdir debug
cd debug
cmake -DCMAKE_BUILD_TYPE=Debug ..
make
```