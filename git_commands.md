## git commands
git init
- This command initializes a new Git repository in the current directory. It creates a .git subdirectory that contains all the necessary metadata for the repository.
  
git status
- This command displays the current state of the working directory and the staging area. It shows which files have been modified, which files are staged for commit, and which files are untracked.

git checkout -b <branch_name>
- This command creates a new branch with the specified name and switches to that branch. It is useful for starting new features or experiments without affecting the main codebase.

git add <file_name>
- This command adds the specified file(s) to the staging area, preparing them to be included in the next commit. You can also use `git add .` to stage all changes in the current directory.

git commit -m "<commit_message>"
- This command creates a new commit with the changes that have been staged. The `-m` option allows you to provide a commit message directly in the command line.
- This is some new changes
- 
