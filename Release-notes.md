### Releases

- [Since last release](#since-last-release)
- [EGSnrc 2019](#egsnrc-2019)
- [EGSnrc 2018](#egsnrc-2018)
- [EGSnrc 2017](#egsnrc-2017)
- [EGSnrc 2016](#egsnrc-2016)


### Since last release

Listed below are the most notable changes introduced in the development branch since the [2020 release](https://github.com/nrc-cnrc/EGSnrc/releases). For detailed information, browse the [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/develop) of the develop branch, or use the command `git log develop` in a local clone. You may also review the list of [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?q=is%3Aissue+is%3Aclosed) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed).


### EGSnrc 2020

Listed below are the most notable changes introduced in [EGSnrc 2020](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2020). For more detailed information, see [pull request #574](https://github.com/nrc-cnrc/EGSnrc/pull/574) or browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/tree/v2020). You may also consult the list of [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?q=is%3Aissue+is%3Aclosed) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed), or else use the command `git log v2020` in a local clone.

| EGSnrc Core
|:------------------------------------------------------------
| [#503](https://github.com/nrc-cnrc/EGSnrc/pull/503) Fix search delimiters in medium data file
| [#547](https://github.com/nrc-cnrc/EGSnrc/pull/547) Increase array defaults, decrease EPSEMFP
| [#536](https://github.com/nrc-cnrc/EGSnrc/pull/536) Fix an infinite loop that could rarely occur during annihilation

| GUIs
|:------------------------------------------------------------
| [#568](https://github.com/nrc-cnrc/EGSnrc/pull/568) Fix egs_view crash when viewing tracks in Windows
| [#545](https://github.com/nrc-cnrc/EGSnrc/pull/545) Remove IPARALLEL and PARNUM options from dosxyz_gui

| egs++
|:------------------------------------------------------------
| [#550](https://github.com/nrc-cnrc/EGSnrc/pull/550) Add KERMA calculating application, egs_kerma
| [#525](https://github.com/nrc-cnrc/EGSnrc/pull/525) More robust rotation checking in egs++ transformations
| [#518](https://github.com/nrc-cnrc/EGSnrc/pull/518) Fix a few compiler warnings
| [#559](https://github.com/nrc-cnrc/EGSnrc/pull/559), [#532](https://github.com/nrc-cnrc/EGSnrc/pull/532) Minor bug fixes

| BEAMnrc & DOSXYZnrc
|:------------------------------------------------------------
| [#520](https://github.com/nrc-cnrc/EGSnrc/pull/520) Fix check on WRAILBOT for TARGET leaves
| [#514](https://github.com/nrc-cnrc/EGSnrc/pull/514) Allow odd no. of TARGET/ISOCENTER leaves in SYNCHDMLC
| [#539](https://github.com/nrc-cnrc/EGSnrc/pull/539) Fix minor bug with SYNC CMs

| Miscellaneous
|:------------------------------------------------------------
| [#570](https://github.com/nrc-cnrc/EGSnrc/pull/570) Add Slurm support in parallel job submission script
| [#552](https://github.com/nrc-cnrc/EGSnrc/pull/552) Update AGPL licence with most recent version


### EGSnrc 2019a

This release reverts a bug introduced in EGSnrc 2019, which may cause spurious geometry errors inside egs++ conestack geometries. Please see commit bce4233 for details.

| egs++
|:------------------------------------------------------------
| [#534](https://github.com/nrc-cnrc/EGSnrc/pull/534) Revert "Avoid infinite loop in conestack geometry"


### EGSnrc 2019

Listed below are the most notable changes introduced in [EGSnrc 2019](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2019). For more detailed information, browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/tree/v2019), or else use the command `git log v2019` in a local clone. You may also consult the list of [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+created%3A%3C%3D2019-04-11) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed+created%3A%3C%3D2019-04-11) preceding this release.


| EGSnrc Core
|:------------------------------------------------------------
| [#415](https://github.com/nrc-cnrc/EGSnrc/pull/415), [#426](https://github.com/nrc-cnrc/EGSnrc/pull/426) Limit vacuum step size in magnetic field
| [#211](https://github.com/nrc-cnrc/EGSnrc/pull/211) Enhanced EM-field transport (disabled by default)

| GUIs
|:------------------------------------------------------------
| [#417](https://github.com/nrc-cnrc/EGSnrc/pull/417) Add Qt5 support to all Qt GUIs
| [#427](https://github.com/nrc-cnrc/EGSnrc/pull/427), [#476](https://github.com/nrc-cnrc/EGSnrc/pull/476) Update the egs_view GUI

| egs++
|:------------------------------------------------------------
| [#472](https://github.com/nrc-cnrc/EGSnrc/pull/472) Add radiative splitting ausgab object
| [#457](https://github.com/nrc-cnrc/EGSnrc/pull/457), [#352](https://github.com/nrc-cnrc/EGSnrc/pull/352) Fix egs++ beam source bugs
| [#454](https://github.com/nrc-cnrc/EGSnrc/pull/454) Fix tutor7pp ausgab and output bugs
| [#308](https://github.com/nrc-cnrc/EGSnrc/pull/308) Add egs++ dynamic motion of beam source (EGS_DynamicSource)
| [#418](https://github.com/nrc-cnrc/EGSnrc/pull/418) Add egs++ phase-space scoring, the egs_phsp_scoring ausgab object
| [#386](https://github.com/nrc-cnrc/EGSnrc/pull/386), [#496](https://github.com/nrc-cnrc/EGSnrc/pull/496), [#521](https://github.com/nrc-cnrc/EGSnrc/pull/521) Radionuclide source improvements
| [#481](https://github.com/nrc-cnrc/EGSnrc/pull/481) Add the egs_app template application
| [#462](https://github.com/nrc-cnrc/EGSnrc/pull/462) Fix a number of geometry errors

| BEAMnrc & DOSXYZnrc
|:------------------------------------------------------------
| [#455](https://github.com/nrc-cnrc/EGSnrc/pull/455), [#484](https://github.com/nrc-cnrc/EGSnrc/pull/484), [#519](https://github.com/nrc-cnrc/EGSnrc/pull/519) Numerous SYNCHDMLC and DYNVMLC improvements

| Miscellaneous
|:------------------------------------------------------------
| [#407](https://github.com/nrc-cnrc/EGSnrc/pull/407) Add support for fish shell in linux
| [#444](https://github.com/nrc-cnrc/EGSnrc/pull/444) Add distribution tools to a new `admin` branch
| [#428](https://github.com/nrc-cnrc/EGSnrc/pull/428) Add a getting-started manual
| [#432](https://github.com/nrc-cnrc/EGSnrc/pull/432) Change -ffast-math to -mtune=native
| [#508](https://github.com/nrc-cnrc/EGSnrc/pull/508) Fix parallel runs on Windows


### EGSnrc 2018

Listed below are the most notable changes introduced in [EGSnrc 2018](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2018). For more detailed information, browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/tree/v2018), or else use the command `git log v2018` in a local clone. You may also consult the list of [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+created%3A%3C%3D2018-04-18) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed+created%3A%3C%3D2018-04-18) preceding this release.

For more information on a particular commit, see the corresponding issue or pull request! After clicking on a commit below, a link to the pull request or issue may be referenced at the top of the page as "Fix #nnn" or "Merge #nnn".

| Changes and corresponding commits
|:------------------------------------------------------------
| Fix electron rest mass bug                  <br/> [1c1cdb2](https://github.com/nrc-cnrc/EGSnrc/commit/1c1cdb2)
| Implement magnetic field scaling and a source for Fano testing under magnetic fields<br/> [3b6b16c](https://github.com/nrc-cnrc/EGSnrc/commit/3b6b16c)
| Fix charged particle fluence calculation in cavity           <br/> [2d35318](https://github.com/nrc-cnrc/EGSnrc/commit/2d35318)
| Fix energy deposition artifact in the lowest energy bin in FLURZnrc <br/> [bdcd55f](https://github.com/nrc-cnrc/EGSnrc/commit/bdcd55f)
| Fix EADL atomic relaxations inconsistencies, and improve sub-threshold energy deposition   <br/> [71c6585](https://github.com/nrc-cnrc/EGSnrc/commit/71c6585), [94ce4b5](https://github.com/nrc-cnrc/EGSnrc/commit/94ce4b5), [c2d8672](https://github.com/nrc-cnrc/EGSnrc/commit/c2d8672), [ba288e0](https://github.com/nrc-cnrc/EGSnrc/commit/ba288e0), [6d487e7](https://github.com/nrc-cnrc/EGSnrc/commit/6d487e7), [af4a48a](https://github.com/nrc-cnrc/EGSnrc/commit/af4a48a)
| Fix photoelectric cross sections for elements 88 and 90 <br/> [d6dd633](https://github.com/nrc-cnrc/EGSnrc/commit/d6dd633)
| Fix uncertainty correlations in the `g` application with multiple energies<br/> [babf4de](https://github.com/nrc-cnrc/EGSnrc/commit/babf4de)
| Resolve infinite values when running EDKnrc with a spectrum source <br/> [e763851](https://github.com/nrc-cnrc/EGSnrc/commit/e763851)
| Implement a new egs++ source to model radionuclides directly from ENSDF data files <br/> [9c3cacf](https://github.com/nrc-cnrc/EGSnrc/commit/9c3cacf)
| Fix arrays and latch in egs++ iaea_phsp_source <br /> [bab2e86](https://github.com/nrc-cnrc/EGSnrc/commit/bab2e86)
| Add "renormalized" photoelectric cross sections and ICRU90 recommended values for key data **(Changes default transport parameters)** <br /> [fca7801](https://github.com/nrc-cnrc/EGSnrc/commit/fca7801) <br /> 
| Fix rest mass and energy in DOSXYZnrc source 20 <br /> [ca35d90](https://github.com/nrc-cnrc/EGSnrc/commit/ca35d90)
| Fix angular sampling in egs++ isotropic sources <br /> [ef7b54c](https://github.com/nrc-cnrc/EGSnrc/commit/ef7b54c)
| Fix density for RW-1 material <br /> [494daf9](https://github.com/nrc-cnrc/EGSnrc/commit/494daf9)
| Add .3ddose output to egs++ dose scoring object <br /> [7e5bf07](https://github.com/nrc-cnrc/EGSnrc/commit/7e5bf07)
| Improve cavity fluence calculation <br /> [de1717c](https://github.com/nrc-cnrc/EGSnrc/commit/de1717c)
| Fix egs++ particle tracks crash on Windows 10 <br /> [dc5c53c](https://github.com/nrc-cnrc/EGSnrc/commit/dc5c53c)

### EGSnrc 2017

Listed below are the most notable changes introduced in [EGSnrc 2017](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2017). For more detailed information, browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/tree/v2017), or else use the command `git log v2017` in a local clone. You may also consult the list of [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+created%3A%3C%3D2017-01-31) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed+created%3A%3C%3D2017-01-31) preceding this release.


Listed below are the most notable changes introduced in EGSnrc 2017. For detailed information on all changes, see the [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/master) online, or use the command `git log` in a local clone. You may also review the list of [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?q=is%3Aissue+is%3Aclosed) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed). 

| Changes and corresponding commits
|:------------------------------------------------------------
| Fix clockwise rotation around y-axis (egs++ transformations) <br/> [0cf6670](https://github.com/nrc-cnrc/EGSnrc/commit/0cf6670) <br/>***Requires a change to egs++ input files***
| Add particle track clipping in `egs_view` <br/> [ac9661a](https://github.com/nrc-cnrc/EGSnrc/commit/ac9661a)
| Improve`egs_view` efficiency <br/> [7df6720](https://github.com/nrc-cnrc/EGSnrc/commit/7df6720), [3b5d808](https://github.com/nrc-cnrc/EGSnrc/commit/3b5d808), [1f98861](https://github.com/nrc-cnrc/EGSnrc/commit/1f98861)
| Improve`egs_view` interface <br/> [5148293](https://github.com/nrc-cnrc/EGSnrc/commit/5148293), [6f68950](https://github.com/nrc-cnrc/EGSnrc/commit/6f68950)
| Update electron rest mass                 <br/>   [1eaf898](https://github.com/nrc-cnrc/EGSnrc/commit/1eaf898)
| Fix multiple scattering coefficients      <br/>   [a93c726](https://github.com/nrc-cnrc/EGSnrc/commit/a93c726)
| Fix kerma calculation in g and DOSRZnrc   <br/>   [5ce91b4](https://github.com/nrc-cnrc/EGSnrc/commit/5ce91b4)
| Fix error in fluence in DOSXYZnrc         <br/>   [ae360a8](https://github.com/nrc-cnrc/EGSnrc/commit/ae360a8)
| Fix gas pressure input                    <br/>  [5e5bb60](https://github.com/nrc-cnrc/EGSnrc/commit/5e5bb60), [0520ca4](https://github.com/nrc-cnrc/EGSnrc/commit/0520ca4)
| Add an egs++ rounded rectangle cylinder geometry <br/> [b99e3b5](https://github.com/nrc-cnrc/EGSnrc/commit/b99e3b5)
| Implement floating-point tolerance in egs++ geometry library <br/> [104bdf3](https://github.com/nrc-cnrc/EGSnrc/commit/104bdf3)
| Add elementary examples for egs++ geometries and sources <br/> [881924d](https://github.com/nrc-cnrc/EGSnrc/commit/881924d), [c952bce](https://github.com/nrc-cnrc/EGSnrc/commit/c952bce)
| Add region labels to egs_chamber and egs_dose_scoring <br/> [f5a73d3](https://github.com/nrc-cnrc/EGSnrc/commit/f5a73d3)
| Fix egs++ geometry bugs  <br/>  [cb71367](https://github.com/nrc-cnrc/EGSnrc/commit/cb71367), [0cf6670](https://github.com/nrc-cnrc/EGSnrc/commit/0cf6670), [9ef97f1](https://github.com/nrc-cnrc/EGSnrc/commit/9ef97f1), [23763c2](https://github.com/nrc-cnrc/EGSnrc/commit/23763c2), [7c5007d](https://github.com/nrc-cnrc/EGSnrc/commit/7c5007d), [2d2d41d](https://github.com/nrc-cnrc/EGSnrc/commit/2d2d41d), [c96b43d](https://github.com/nrc-cnrc/EGSnrc/commit/c96b43d), [23e4657](https://github.com/nrc-cnrc/EGSnrc/commit/23e4657)
| Fix IAEA phase space file bugs <br/>  [214bf92](https://github.com/nrc-cnrc/EGSnrc/commit/214bf92), [6fc6704](https://github.com/nrc-cnrc/EGSnrc/commit/6fc6704), [15b2286](https://github.com/nrc-cnrc/EGSnrc/commit/15b2286), [7aba526](https://github.com/nrc-cnrc/EGSnrc/commit/7aba526), [d70e11d](https://github.com/nrc-cnrc/EGSnrc/commit/d70e11d), [cf8b24d](https://github.com/nrc-cnrc/EGSnrc/commit/cf8b24d)
| Fix bugs in EGSnrc graphical user interfaces <br/>  [1824675](https://github.com/nrc-cnrc/EGSnrc/commit/1824675), [c2cb50e](https://github.com/nrc-cnrc/EGSnrc/commit/c2cb50e), [47e2057](https://github.com/nrc-cnrc/EGSnrc/commit/47e2057), [edad0d7](https://github.com/nrc-cnrc/EGSnrc/commit/edad0d7)
| Fix and improve pegs4 and pegsless input <br/>  [1d0f21a](https://github.com/nrc-cnrc/EGSnrc/commit/1d0f21a), [4ba117b](https://github.com/nrc-cnrc/EGSnrc/commit/4ba117b), [94f66d6](https://github.com/nrc-cnrc/EGSnrc/commit/94f66d6), [b9d473e](https://github.com/nrc-cnrc/EGSnrc/commit/b9d473e), [20ff345](https://github.com/nrc-cnrc/EGSnrc/commit/20ff345)


### EGSnrc 2016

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