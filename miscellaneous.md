# How to find the changeset that introduced a bug

It often happens that you realize that something is broken and that it has been broken for a while. With `git bisect`, you can figure out exactly when it became broken. When you know that, it is often much easier to fix the problem.

It works like this. You start by marking the current revision as bad since it contains the bug:

```Shell
$ git bisect bad
You need to start by "git bisect start"
Do you want me to do it for you [Y/n]? y
```

You then jump back in history to a point where you hope the bug is not present:

```Shell
$ git checkout HEAD~100
Note: checking out 'HEAD~100'.
```

You have to test your software at this revision and if the bug is not present, then you can mark it as good:

```Shell
$ make tests
...
$ git bisect good
Bisecting: 675 revisions left to test after this (roughly 10 steps)
```

If `HEAD~100` is known to be good you can directly issue the command `git bisect good HEAD~100`.

When you marked it as good, Git updated your working copy to a place roughly in the middle between the good and bad changesets. You now have to test this changeset and mark it good/bad.

```Shell
$ make tests
...
$ git bisect good
Bisecting: 337 revisions left to test after this (roughly 9 steps)
```

Continue like this until Git has narrowed the search down to a single changeset.

You still have to do the debugging yourself, but using `git bisect` saves you from keeping track of which changesets you have already tested and which you still need to test.

When you're finished using the `git bisect` command in a repository, you can use the `git bisect reset` command to drop the information it was using to drive your search.

(as a reference the same procedure is described by [Martin Geisler on Stackoverflow](http://stackoverflow.com/users/110204/martin-geisler) for `hg`)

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