## Scope
This workflow may be used to transform transcribed dramatic text in a .docx file to a TEI file that may be incorporated into NeoLatDraCor. We provide .docx files with transcribed dramatic texts that may be prepared for incorporation into NeoLatDraCor in [this folder](https://github.com/dracor-org/neolatdracor/tree/main/docx).  
## Routine  
1. Choose one of the .docx files with transcribed texts in [this folder](https://github.com/dracor-org/neolatdracor/tree/main/docx). 
2. Clone the neolatdracor repo and create a branch to later commit the marked-up file. The branch name should indicate the name of the play you will work on. Please directly push the empty created branch to the repository and create a pull request.  
3. Mark up information in the .docx file following the Word Markup Guidelines [in this folder](https://github.com/dracor-org/neolatdracor/tree/main/guidelines). Please follow the guidelines very closely to ensure that the transformation of the marked-up file works properly.
3. Commit your marked-up .docx file to your branch. Update the pull request.  
4. The marked-up file will be converted to TEI through an XProc pipeline. It will be available here.
5. Revise the generated TEI file for any remaining issues. You may do this in the oXygen XML editor, using the oXygen framework. 
6. Commit your revised TEI file to your branch. Update the pull request. 

## Comments
* If you are not familiar with git, contact the [chief-editor of the NeoLatDraCor](https://github.com/dracor-org/neolatdracor/blob/main/README.md) for support.
* If you would like to contribute a play not yet in the repository, feel free to contact the chief-editor and/or create a pull request.

This workflow has been developed and revised during the 1st NeoLatDraCor hackathon from 22 to 23 May 2025 in Prague.