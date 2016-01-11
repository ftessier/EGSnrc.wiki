- [[What does "EGSnrc" mean? How is it pronounced?|faq#what-does-egsnrc-mean-how-is-it-pronounced]]<br/>
- [[Where is BEAMnrc?|faq#where-is-beamnrc]]
- [[Where is the EGSnrc documentation?|faq#where-is-the-egsnrc-documentation]]
- [[How is EGSnrc versioned?|faq#how-is-egsnrc-versioned]]
- [[How do I cite the EGSnrc software?|faq#how-do-i-cite-the-egsnrc-software]]

-----------------------


#### What does "EGSnrc" mean? How is it pronounced?

EGSnrc is an acronym of "Electron Gamma Shower, National Research Council", because this sofware models particule "showers" induced by the passage of electrons and photons (and positrons) in materials. The current version has been developed at the National Research Council of Canada, in Ottawa, Canada. We pronounce it "eggs-N-R-C", but others prefer to spell out all the letters as "E-G-S-N-R-C". 


#### Where is BEAMnrc?

The linear accelerator modelling tool BEAMnrc is now integrated and installed as part of EGSnrc, so you no longer need to download and install it as a separate package.


#### Where is the EGSnrc documentation?

The EGSnrc user manuals are available online in PDF or HTML format from http://nrc-cnrc.github.io/EGSnrc.


#### How is EGSnrc versioned?

Every change in a git repository is uniquely identified with a 160-bit (40 hexadecimal digits) hash value, which provides the possibility to refer to a very specific point in the project, for example discuss a particular issue or refer to a specific change in the code, for example, commit [98c008213fef79506e6d9e87a444a139b0f79cc5](https://github.com/nrc-cnrc/EGSnrc/commit/98c008213fef79506e6d9e87a444a139b0f79cc5); tt is usually sufficient to quote the first 7 characters of the commit number, such as [98c0082](https://github.com/nrc-cnrc/EGSnrc/commit/98c008213fef79506e6d9e87a444a139b0f79cc5).


#### How do I cite the EGSnrc software?

In publications you should cite the software via the [EGSnrc user manual](http://nrc-cnrc.github.io/EGSnrc/doc/pirs701-egsnrc.pdf):
```
I Kawrakow, E Mainegra-Hing, DWO Rogers, F Tessier, BRB Walters. 
The EGSnrc Code System: Monte Carlo simulation of electron and photon transport. 
Technical Report PIRS-701, National Research Council Canada (2015).
```
The BibTeX entry for this citation is:
```bibtex
@techreport{egsnrc,
    author={I. Kawrakow and E. Mainegra-Hing and D.~W.~O. Rogers and F. Tessier and B.~R.~B. Walters},
    title={The {EGSnrc} code system: {M}onte {C}arlo simulation of electron and photon transport},
    number={PIRS-701},
    institution={National Research Council Canada},
    url={http://nrc-cnrc.github.io/EGSnrc/doc/pirs701-egsnrc.pdf},
    year={2015}
}
```