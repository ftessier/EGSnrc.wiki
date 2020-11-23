There is a single EGSnrc web page hosted via github pages at http://nrc-cnrc.github.io/EGSnrc/. The EGSnrc manuals are prominently accessible at the top of this page for convenience. The web site files are located on the `gh-pages` branch of the repository, which is automatically served on the github.io domain. This branch can be viewed on github, or checked out from a local clone with `git checkout gh-pages`.

#### Update documentation

The content of the `gh-pages` branch is downloaded in every clone the EGSnrc repository, hence committing new binary files for the manuals will rapidly bloat the whole project. Update to binary files might require storage of the entire new version of the binary, compared to text files which can be stored as small diffs.

To prevent bloating, we resort to git LFS (Large File Storage), which simply records links to binary documents, which are hosted on a file storage backend outside the repository itself. Filtering those links to recover or store the file upon pulling and pushing changes is transparent and integrated in the git workflow. However, one must install `git lfs` for git to filter LFS links, see https://git-lfs.github.com/ for installation details.

Most linux distribution offer `git-lfs` as a package, for example on CentOS it can be installed with `yum install git-lfs`. Then, each user should perform a one-time initialization with `git lfs install`. Note that without git LFS, the file links are uploaded and downloaded, instead of the files, but this is not harmful to the repository (as long as the link files are not modified or deleted, of course). So one could work temporarily without git LFS installed, as long as access to the binary files is not necessary.

The files that are filtered out to be stored on git LFS are set per directory via filter instructions in a `.gitattributes` file.