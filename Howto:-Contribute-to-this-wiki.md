# Intro
This page describes how to contribute changes to the wiki of the pndaproject.
The procedure also walks the reader through an example scenario. In these examples, the example specific naming (_stephanesan_ and _124_) are provided in italics to emphasize that they should not be copied over. 

### Example specific names:   
_stephanesan_: the GitHub account used in this example (replace with your account name).    
_124_: the issue number used in this example (replace with your issue number, see first step). 

### The process involves the following steps:
* Raise an issue.
* Get a public and local copy. 
* Make your local changes and publish them.
* Request a merge.

## Raise an issue on the pnda project.
Go to the issues tab of the project and create a new issue. Assign it to yourself and label it with 'wiki'.   
>Example:    
>   [https://github.com/pndaproject/pnda/issues/_124_](https://github.com/pndaproject/pnda/issues/124)

## Create a public copy of the original wiki repo under your own account:

1. In the GitHub UI go to the original repo (pndaproject/pnda) where you will fork your own copy of the original repo onto your account (named _stephanesan_ under these examples) using the GitHub ‘fork’ button. You should now see a repo under your account with the same name (let's say we now have _stephanesan_/pnda).    
  
2. In the GitHub UI (under your account now), go to the wiki tab to create an first page (this initial page creation will get lost in the next steps, so don't put your change in here yet) and make sure to save this first page at the end. This step is needed to instantiate the wiki repo and you should now see a test box entitled ‘Clone this wiki locally’ (for example: 
[https://github.com/_stephanesan_/pnda.wiki.git](https://github.com/stephanesan/pnda.wiki.git)) left of the new page. Make a copy of this URL.    

3. We will now update our own repo with the content of the original repo. If this is the first time, go to 3.i, otherwise go directly to 3.ii  

   1.  Under your local machine now, make a local copy of the original repo’s wiki and push the original content onto your own repo.        
Example:    
`git clone https://github.com/pndaproject/pnda.wiki.git; cd pnda.wiki`     
`git remote add` _stephanesan_ `https://github.com/`_stephanesan_`/pnda.wiki.git`     
`git push -f` _stephanesan_ `master`    
 
   2. Go under your local copy and update your own repo’s wiki.    
Example:   
`checkout master`    
`git pull origin`    
`git push` _stephanesan_

## Apply and publish your changes under your own public repo:

1) Create a branch to work on based on the Issue number you are working on.     
Example for [https://github.com/pndaproject/pnda/issues/_124_](https://github.com/pndaproject/pnda/issues/124)) use:    
`git checkout -b ISSUE-`_124_
2) Make you edits, add your files, … on your branch.
3) When you are satisfied with your changes, push them to your public repo.    
Example:      
`git push` _stephanesan_  `ISSUE-`_124_

## Finally, request to merge your contribution:
Inform the pndaproject maintainers about your patch using the issue entry you create in the first step.     
In the issue entry, the url to your repo and the branch name that contains the issue resolution.     
Example:    
> repo: `https://github.com/`_stephanesan_`/pnda.wiki.git`.   
> branch: `ISSUE-`_124_
