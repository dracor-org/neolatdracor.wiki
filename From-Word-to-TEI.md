## Scope
This workflow may be used to transform transcribed dramatic text in a .docx file to a TEI file that may be incorporated into NeoLatDraCor. We provide .docx files with transcribed dramatic texts that may be prepared for incorporation into NeoLatDraCor in [this folder](https://github.com/dracor-org/neolatdracor/tree/main/docx).  
## Routine  
1. Choose one of the .docx files with transcribed texts in [this folder](https://github.com/dracor-org/neolatdracor/tree/main/docx). Make sure to select a .docx file nobody else is working on by checking the current branches to avoid a later merge conflict. 
2. Clone the neolatdracor repository and create a branch to later commit the marked-up file. The branch name should indicate the name of the play you will work on. Please directly push the empty created branch to the repository and create a pull request.  
3. Mark up information in the .docx file following the Word Markup Guidelines [in this folder](https://github.com/dracor-org/neolatdracor/tree/main/guidelines). Please follow the guidelines very closely to ensure that the transformation of the marked-up file works properly.
4. Commit your marked-up .docx file to your branch. Update the pull request.  
5. Wait for a TEI file to be generated and added to your pull request. Currently, this needs to be done by a project member able to run the XProc transformation pipeline. We may automate this process later or make it easier for encoders to generate the TEI file themselves. You will be notified in the pull request once this is done. You will then be able to pull from the GitHub branch to make the TEI file available to your local computer.
6. Depending on the feedback on your pull request, you may need to revise the markup in the .docx file. If this markup is fine, you can continue with step 7. Otherwise, revise the .docx file and go back to step 4.
7. Revise the generated TEI file for any remaining issues. You may do this in the oXygen XML editor, using the [DraCor oXygen Framework](https://github.com/dracor-org/neolatdracor/wiki/Encoding-Workflow-with-the-DraCor-oXygen-Framework). 
8. Commit your revised TEI file to your branch. Update the pull request. 

## Comments
* If you are not familiar with git, contact the [chief editor of the NeoLatDraCor](https://github.com/dracor-org/neolatdracor/blob/main/README.md) for support.
* If you would like to contribute a play not yet in the repository, feel free to contact the [chief editor](https://github.com/dracor-org/neolatdracor/blob/main/README.md) and/or create a pull request.

This workflow has been developed and revised during the 1st NeoLatDraCor hackathon from 22 to 23 May 2025 in Prague.


_written by Julia Jennifer Beine and Carsten Milling_