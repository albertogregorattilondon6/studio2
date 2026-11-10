**Ref:**      
https://git-scm.com/book/en/v2/  
https://www.w3docs.com

## What's git
- Keep track of all files in a project and Record any changes
- Restore previous versions of files
- Merge code from different computers and different team members


## Initialise git
`git config --global user.name "Your Name"`  
`git config --global user.mail "your e-mail"`

## Check config
`git config --list`  
`git config user.name`

## Help 
`git help`  
`git help commit`

## Bash navigation essentials

**pwd** = current directory  
**ls** 	= lists folders/files  
**httpsmkdir** = create a directory  
**rm -r** = deletes non-empty directories  
**rm -d** = removes empty directories  
**cd ..** = move 1 level down  
**cd** /c/dir/ = change to directory c:\dir  
**touch** [filename]	= create a file  
**vi** [filename] = visualize (open) a file (then type :qa to exit vi)  
**clear** =clear the screen  
**Q** key to exit in case of (END)  

## Initialise a repository
### We can obtain a Git repository in one of the following ways:
1. You can take a local directory that is currently not under version control, and turn it into a Git repository, or  
2. You can clone (copy) an existing Git repository from elsewhere into a new directory.

### The git clone command initializes a new Git repo on your local machine.  
`git clone https://github.com/albertogregoratti/dbt.git`  

First we need to create a local repository in the project's root directory (folder). Afterwards, Git can track project files and directories and add them to the repository. 
Technically a repository is just a (hidden) directory in the project's root directory. 

**git init** = initialise a repository from a folder (empty or not: if files are present, add and commit)
**git clone** <repository> <directory> clones a repository at <repository> into a local folder called <directory> 

`git clone https://github.com/ag/studio.git /home/al/dev/projects/`

## Add and Commit files
If you want to start version-controlling existing files (as opposed to an empty directory), you should probably begin tracking those files and do an initial commit. You can accomplish that with a few git add commands that specify the files you want to track, followed by a git commit.

#### Add and Commit changes a file status (= moving to a different logical area)
### Working Area --> Staging Area --> Repository  
When you move files to the staging area, you actually gather and prepare files for Git before committing them to the local repository.

**git add .** = add all to the staging area  
**git add --all** = add all files within any sub folder in the project folder  
**git add filename** = add a file to the staging area  
**git commit -m "message"** = add a file to the repository (taking a snapshot of the file)  
**git commit -m "message" -- file1 file2** 

A commit to a repository is a snapshot of the current state of the project's root directory.

**git commit -am "message"** = shortcut to commit straight to repo from working area. Attention: it moves everything from working to repo
