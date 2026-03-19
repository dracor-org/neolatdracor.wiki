# Scope
You may start your contribution to NeoLatDraCor by encoding a Neo-Latin play directly in TEI in the Oxygen XML Editor. To support this workflow, you may use the [DraCor Oxygen framework](https://github.com/dracor-org/dracor-oxygen-framework). 

# Routine
1. Choose a NeoLatin text from our overview (link t.b.a.) to encode it in the [Oxygen XML Editor](https://www.oxygenxml.com/). Make sure to select a play nobody else is working on by checking the current branches in the neolatdracor repository to avoid a later merge conflict.
2. Clone the neolatdracor repository and create a branch to later commit the encoded TEI file. The branch name should indicate the name of the play you will work on. Please directly push the empty created branch to the repository and create a pull request.
3. Encode the play in the Oxygen XML Editor. To support this process, you may use the [DraCor Oxygen framework](https://github.com/dracor-org/dracor-oxygen-framework). The NeoLatDraCor Editing style supports encoding the dramatic text itself. The NeoLatDraCor Header style supports encoding metadata about the text in the teiHeader element, etc. Note also the [[FAQs on Encoding Plays for NeoLatDraCor in TEI]]. 
4. Once you have a ready TEI file that validates against the latest version of the [DraCor schema](https://github.com/dracor-org/dracor-schema), you may commit the TEI file to your branch and update your pull request to contribute the TEI file to NeoLatDraCor.
5. Depending on the feedback on your pull request, you may need to revise the TEI file. If the TEI file is fine, the routine ends here. Otherwise, revise the TEI file, commit it to your branch, and update your pull request.

# Comments

* Notes on steps 1 to 4: If the play you selected for encoding is listed in our overview (link t.b.a), we will provide the metadata. We are currently working on a workflow to generate TEI skeletons that already include the metadata from a central metadata file (link t.b.a.). You may then add the dramatic text itself to this skeleton file, encode it and thus complete the TEI file.  
* If you would like to contribute a play that has not been included in our overview (link t.b.a.), feel free to contact the chief editor and/or create a pull request. Note that any (edited) text to be published in NeoLatDraCor must be in the public domain or the copyright owner(s) of the text edition must have granted permission for its publication under the [CC0 licence](https://creativecommons.org/publicdomain/zero/1.0/).
* If you are not familiar with git, contact the [chief editor of the NeoLatDraCor](https://github.com/dracor-org/neolatdracor/blob/main/README.md) for support.

This workflow has been developed and revised during the 1st NeoLatDraCor hackathon from 22 to 23 May 2025 in Prague.

_written by Julia Jennifer Beine_