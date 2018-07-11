### This document gives information on releases and in particular, how to create them.


### General Information

Releases in XBraid are assigned a number of the form MAJOR.MINOR.PATCH, where an increment in one of the digits denotes the following (in general):

* MAJOR - major changes, note that this must be incremented if backward incompatible (API changes)
* MINOR - new features
* PATCH - bug fixes or other trivial changes

This approach is based loosely on Semantic Versioning, but ultimately the decision about any particular release name is subjective.


### Creating New Releases

1. Decide on a version number, per above, and change the following text-strings to the correct value:
    * braid/docs/developer_manual_header.tex   ... & {\Large Version 2.0.0} \\ 
    * braid/docs/user_manual_header.tex        ... & {\Large Version 2.0.0} \\
 
1. Update CHANGELOG to reflect important changes reflected in the commit history

1. Make sure that the regression tests pass cleanly (see [Testing](https://github.com/XBraid/xbraid/wiki/Regression-Tests)).
 
1. Review documentation, especially 
braid/docs/user_manual.pdf
 
1. Create release tag with the command
git tag -a vMAJOR.MINOR.PATCH   -m   "XBraid version MAJOR.MINOR.PATCH"

1. Commit your new tag with the commit message
git push origin --tags 
 
1. Go to the Releases-->Tags Page, and edit the release notes.
    * Drag and drop the user_manual.pdf and developer_manual.pdf as release assets
    * Add this string "See CHANGELOG for details of new features."

1. Double check the links for the manuals and tar-balls 


### Finding Release Information

Each release version of XBraid has version information in the file braid/VERSION, such as

    XBraid Version: 
    1.1 beta
 
    XBraid Git Hash: 
    976f1e289387b502c44e2dcbc653b5ad5fe96e31
 
    Date: 
    2015.03.22 at 20.31
