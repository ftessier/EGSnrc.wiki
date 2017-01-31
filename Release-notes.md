

#### Next release (2017)

Here are notable changes introduced in the `develop` branch of the EGSnrc project, which are likely to be included in the next release. If you want to use or test these changes right away, clone the EGSnrc repository and `git checkout develop` before you run the configuration script or the installer. For detailed information on all changes, see the [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/develop) online, or use the command `git log` in a local clone. You may also review the [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?q=is%3Aissue+is%3Aclosed).

| Commit                   | Description                  
|:-------------------------|:-----------------------------------
| [2a4caa9](https://github.com/nrc-cnrc/EGSnrc/commit/2a4caa9) | Fix #42: sampling bug in egs_shape_collection
| [1107d17](https://github.com/nrc-cnrc/EGSnrc/commit/1107d17) | Fix #41: solve midpoint bug in cylinder shape

| Change                   | More information                  
|:-------------------------|:-----------------------------------
| Add particle track clipping in `egs_view` | Commit [ac9661a](https://github.com/nrc-cnrc/EGSnrc/commit/ac9661a)
| Improve`egs_view` efficiency | Commits [7df6720](https://github.com/nrc-cnrc/EGSnrc/commit/7df6720), [3b5d808](https://github.com/nrc-cnrc/EGSnrc/commit/3b5d808), [1f98861](https://github.com/nrc-cnrc/EGSnrc/commit/1f98861)
| Improve`egs_view` interface | Commits [5148293](https://github.com/nrc-cnrc/EGSnrc/commit/5148293), [6f68950](https://github.com/nrc-cnrc/EGSnrc/commit/6f68950)
| Fix multiple scattering coefficients |  Commits [a93c726](https://github.com/nrc-cnrc/EGSnrc/commit/a93c726)


| Significant bugs fixed | [0cf6670](https://github.com/nrc-cnrc/EGSnrc/commit/0cf6670), [9ef97f1](https://github.com/nrc-cnrc/EGSnrc/commit/9ef97f1), [1107d17](https://github.com/nrc-cnrc/EGSnrc/commit/1107d17), [c89f8ff](https://github.com/nrc-cnrc/EGSnrc/commit/c89f8ff), [e18770c](https://github.com/nrc-cnrc/EGSnrc/commit/e18770c), [0cf6670](https://github.com/nrc-cnrc/EGSnrc/commit/0cf6670), [c96b43d](https://github.com/nrc-cnrc/EGSnrc/commit/c96b43d),  [2d2d41d](https://github.com/nrc-cnrc/EGSnrc/commit/2d2d41d), 


#### EGSnrc 2016

Listed below are some of the changes introduced in EGSnrc 2016 (since the 2013 release V4-2.4.0). For detailed information on all changes, see the [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/master) online, or use the command `git log` in a local clone. To review the bugs that are fixed in this release, see the list of [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?q=is%3Aissue+is%3Aclosed) or filter the commit history in a local clone, for example: `git log | grep Fix`.

*The commit history of this release only goes back to June 2015, when EGSnrc was ported to the git revision control system.*

| Change                   | More information                  
|:-------------------------|:-----------------------------------
| Licence EGSnrc under AGPL 3.0 | [AGPL licence](https://github.com/nrc-cnrc/EGSnrc/blob/master/LICENCE.md) 
| Port to `git` revision control system, and github | http://nrc-cnrc.github.io/EGSnrc/
| Integrate BEAMnrc into EGSnrc | no separate BEAMnrc installer
| Add *pegsless* mode to define materials by input | Chapter 7 in the [EGSnrc manual](http://nrc-cnrc.github.io/EGSnrc/doc/pirs701-egsnrc.pdf)
| Allow electromagnetic field definition by input | Section 3.14.1 in the [EGSnrc manual](http://nrc-cnrc.github.io/EGSnrc/doc/pirs701-egsnrc.pdf)
| Add parallel processing to `sprrznrc` | Commit [bddd5de](https://github.com/nrc-cnrc/EGSnrc/commit/bddd5de)
| Allow scientific notation for `ncase` in egs++ input | Commit [962f2b5](https://github.com/nrc-cnrc/EGSnrc/commit/962f2b5)
| Implement a style standard for egs++ source code | Commit [574f13e](https://github.com/nrc-cnrc/EGSnrc/commit/574f13e)
| Improve `egs_view` rendering speed | Commit [e954105](https://github.com/nrc-cnrc/EGSnrc/commit/e954105)
| Update Qt GUIs to Qt4 |
| Simplify the configuration GUI |
| Update the configuration scripts |