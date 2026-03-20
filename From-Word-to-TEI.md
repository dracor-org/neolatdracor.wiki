## Scope
This workflow may be used to transform transcribed dramatic text in a .docx file to a TEI file that may be incorporated into NeoLatDraCor. We provide .docx files with transcribed dramatic texts that may be prepared for incorporation into NeoLatDraCor in [this folder](https://github.com/dracor-org/neolatdracor/tree/main/docx).  
To follow this workflow, work with git locally on your computer, e.g., via the GitHub desktop app.  
## Routine
1. [Fork](https://github.com/dracor-org/neolatdracor/fork) the neolatdracor repository in the linked GitHub web interface. (You only need to do this once. If you already have a fork, you can skip this step. But make sure your fork is up to date with the upstream repository.)
1. Choose the .docx file to work on from one of the transcribed texts in [this folder](https://github.com/dracor-org/neolatdracor/tree/main/docx). Make sure to select a .docx file nobody else is working on by checking the current [pull requests](https://github.com/dracor-org/neolatdracor/pulls) to avoid a later merge conflict.
1. In your fork, create a new branch to work on using the branches menu in the GitHub web interface. The branch name should ideally be the same as the file name of the play you will work on, e.g. `dalanthus-dido`. We will call this the topic branch.
1. In the GitHub desktop app, clone your fork and switch to the newly created topic branch.  Please do not work directly on the `main` branch! If the cloning process should freeze, check out [this issue](https://github.com/desktop/desktop/issues/16181).   
1. Mark up information in the .docx file following the Word Markup Guidelines [in this folder](https://github.com/dracor-org/neolatdracor/tree/main/guidelines). Please follow the guidelines very closely to ensure that the transformation of the marked-up file works properly.
1. Commit your marked-up .docx file to your topic branch, in the .docx folder.
1. Create a pull request from your topic branch in the neolatdracor repo. Name the play you are working on in the pull request title. Make sure the "Allow edits from maintainers" option is checked before you create the pull request. If you are not completely finished yet, you may choose to create a draft pull request. We recommend creating the pull request early to let maintainers and other collaborators know that a document is being worked on.
1. If still a work in progress, continue to markup the .docx file and push commits to the topic branch. Once finished, mark the pull request as ready. 
1. Wait for a TEI file to be generated and added to your pull request. Currently, this needs to be done by a project member able to run the XProc transformation pipeline. We may automate this process later or make it easier for encoders to generate the TEI file themselves. You will be notified in the pull request once this is done. You will then be able to pull from the GitHub branch to make the TEI file available to your local computer.
1. Depending on the feedback on your pull request, you may need to revise the markup in the .docx file. If this markup is fine, you can continue with step 11. Otherwise, go back to step 8 and revise the .docx file.
1. Revise the generated TEI file for any remaining issues. You may do this in the oXygen XML editor, using the [DraCor oXygen Framework](https://github.com/dracor-org/neolatdracor/wiki/Encoding-Workflow-with-the-DraCor-oXygen-Framework). 
1. Commit your revised TEI file to your topic branch. Update the pull request. 

## First Steps for Revising the Automatically Generated TEI File
1. Download the generated TEI file from your pull request.
2. Open the file in the Oxygen XML Editor.
3. You may have multiple entries for one character in the `<particDesc>` and multiple IDs per speaker throughout the file. For instance:
```xml
               <person xml:id="ac">
                  <persName>Ac.</persName>
               </person>
               <person xml:id="aco">
                  <persName>Aco.</persName>
               </person>
               <person xml:id="acol">
                  <persName>Acol.</persName>
               </person>
               <person xml:id="acola">
                  <persName>Acola.</persName>
               </person>
               <person xml:id="acolas">
                  <persName>Acolas.</persName>
               </person>
               <person xml:id="acolastus">
                  <persName>Acolastus</persName>
               </person>
```
4. First, unify the speaker IDs throughout the TEI file via the find and replace function. For instance, search for `<sp who="#ac">` and replace it with `<sp who="#acolastus">`, then search for `<sp who="#aco">` and replace it with `<sp who="#acolastus">`, and so on. After unifying all speaker IDs to "acolastus", delete the superfluous entries in the `<particDesc>` and only add/keep the unified ID:
```xml
               <person xml:id="acolastus">
                  <persName>Acolastus</persName>
               </person>
```
5. Search for `<sp who="#unknown">` and add the missing information.
6. Search for `part="">` for the parts of a verse spoken by more than one character (antilabe). Add "I" for the verse beginning, "F" for the verse end, and "M" for any verse part in between, if applicable.

## Comments on the TransLatin Word Files
If you choose to mark up a play related to the TransLatin project in Word, please consider the following aspects.  

The TransLatin team has added the information „/front/“, „/main/“, and „/back/“ in places where they do not belong according to the [NeoLatDraCor Word markup guidelines](https://github.com/dracor-org/neolatdracor/tree/main/guidelines). Please make sure to move these additions to the right place; otherwise, the transformation of your marked-up Word file to TEI will not work properly. 

In some cases, the TransLatin team has not transcribed the title page but added modern bibliographic information. The modern bibliographic information, thus, is not marked up as the title page in Word. You may transcribe and add the missing title page from the source text or digital source, but this is not necessary.

## General Comments
* If you are not familiar with git, contact the [chief editor of NeoLatDraCor](https://github.com/dracor-org/neolatdracor/blob/main/README.md) for support.
* If you would like to contribute a play not yet in the repository, feel free to contact the [chief editor](https://github.com/dracor-org/neolatdracor/blob/main/README.md) and/or create a pull request. Note that any (edited) text to be published in NeoLatDraCor must be in the public domain or the copyright owner(s) of the text edition must have granted permission for its publication under the [CC0 licence](https://creativecommons.org/publicdomain/zero/1.0/).


This workflow has been developed and revised during the 1st NeoLatDraCor hackathon from 22 to 23 May 2025 in Prague.


_written by Julia Jennifer Beine and Carsten Milling_