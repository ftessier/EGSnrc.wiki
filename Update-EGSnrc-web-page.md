There is a single EGSnrc web page hosted via github pages at http://nrc-cnrc.github.io/EGSnrc/. The EGSnrc manuals are prominently accessible at the top of this page for convenience. The web site files are located on the `gh-pages` branch of the repository, which is automatically served on the github.io domain. This branch can be viewed on github, or checked out from a local clone with `git checkout gh-pages`.

#### Update documentation

The content of the `gh-pages` branch is downloaded in every clone the EGSnrc repository, hence committing new binary files for the manuals will rapidly bloat the whole project. Removing the files is not sufficient because they remain in the git history. When updating the documentation, first prune the previous binary files from the repository history (starting from the first commit `e400c8d` on the `gh-pages` branch):
```shell
git clone git@github.com:nrc-cnrc/EGSnrc.git
cd EGSnrc
git checkout gh-pages
git filter-branch --index-filter 'git rm -r --cached --ignore-unmatch doc/pirs\*' -- e400c8d..gh-pages
rm -rf .git/refs/original/
git reflog expire --expire=now --all
git gc --aggressive --prune=now
```
Then create a new `doc` directory and copy the new binaries there so it contains:
```shell
pirs509a-beamnrc.pdf
pirs509c-beamdp.pdf
pirs509e-beamdp-utility.pdf
pirs509f-statdose.pdf
pirs624-dosxyzshow.pdf
pirs701-egsnrc.pdf
pirs702-egsnrc-codes.pdf
pirs794-dosxyznrc.pdf
pirs801-egsinprz.pdf
pirs898/
```

Finally commit and force push changes:
```shell
git add doc
git commit
git push --force
```



Ideally, in the future the documents URLs on the EGSnrc web page would simply link to PDFs added to the release page (like the installers), but unfortunately for the moment github forces a download-only mime-type for anything on the release page, including PDFs, which is inconvenient as it prevents browsing the PDF files on line. 

#### Update the installers

The installers `EGSnrc-configure-linux` and `EGSnrc-configure-windows.exe` are just links to the binaries available on the release page. But make sure to update the tag in the corresponding links in `index.html` to point to the latest release files, e.g., `v2016`.