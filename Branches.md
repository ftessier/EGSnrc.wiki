### EGSnrc git branches

The EGSnrc project adopts a workflow which is very similar the widely used ["git flow" model](http://nvie.com/posts/a-successful-git-branching-model/), with a `master` branch, a `develop` branch, and any number of temporary branches to implement new features or fix issues. (There is also a separate `gh-pages` branch which holds the files for the [EGSnrc website](http://nrc-cnrc.github.io/EGSnrc).)

##### The `master` branch

This is the default branch of the EGSnrc project, the one considered stable for using the software. By default, this is the branch you are on when you clone the repository or download the zipped archive of the software. The branch does not change between releases, except for bug fixes considered critical enough to be integrated right away. About once a year, the `develop` branch is merged into the master branch and tagged as a "release". This branch is protected to disallow pushes, so you should not create a pull request against `master`.

##### The `develop` branch

This is the development branch of the EGSnrc