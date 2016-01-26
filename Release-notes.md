#### EGSnrc 2016

Here are notable changes introduced in EGSnrc 2016 (since the 2013 release V4-2.4.0). For detailed information on all changes, see the [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/master) online, or use the command `git log` in a local clone. To find out about bugs that were fixed in this release, you may also consult the list of [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?q=is%3Aissue+is%3Aclosed) (or filter the commit history in a shell, for example  `git log | grep Fix`).

*The commit history of this release only goes back to June 2015, when EGSnrc was ported to the git revision control system.*


| Change                   | More information                  
|:-------------------------|:-----------------------------------
| Licence EGSnrc under AGPL 3.0 | [AGPL licence](https://github.com/nrc-cnrc/EGSnrc/blob/master/LICENCE.md) 
| Port to `git` revision control system, and github | http://nrc-cnrc.github.io/EGSnrc/
| Integrate of BEAMnrc into EGSnrc | no need to install BEAMnrc separately anymore
| Add *pegsless* mode to define materials by input | Chapter 7 in the [EGSnrc manual](http://nrc-cnrc.github.io/EGSnrc/doc/pirs701-egsnrc.pdf)
| Allow electromagnetic field definition by input | Section 3.14.1 in the [EGSnrc manual](http://nrc-cnrc.github.io/EGSnrc/doc/pirs701-egsnrc.pdf)
| Add parallel processing to `sprrznrc` application | Commit [bddd5de](https://github.com/nrc-cnrc/EGSnrc/commit/bddd5de)
| Allow scientific notation for `ncase` in egs++ input files | Commit [962f2b5](https://github.com/nrc-cnrc/EGSnrc/commit/962f2b5)
| Implement a style standard for egs++ source code | Commit [574f13e](https://github.com/nrc-cnrc/EGSnrc/commit/574f13e)
| Improve egs_view rendering speed | Commit [e954105](https://github.com/nrc-cnrc/EGSnrc/commit/e954105)
| Update Qt GUIs to Qt4 |
| Simplify the configuration GUI |
| Update the configuration scripts |

