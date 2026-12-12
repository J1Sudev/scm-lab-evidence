# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
A commit history records every change with its author, timestamp and message, these makes it easier to track down when a bug is introduced. For example, if an unwanted temporary files started appearing in a project, a maintainer could inspect log to see when an ignore rule is broken. In my scm-lab-evidence history, I can trace "Add README for SCM evidence repository", "Add student name to README" and "Add .gitignore" separately and revert a bad change without losing work.

## Q2. Difference between Git and GitHub
Git is local version control tool on a PC that will track snapshots and branches offline, while GitHub is a cloud hosting platform that stores remote repo with collaboration features like pull requests. As an example, I created and committed to scm-lab-evidence locally using Git commands then push it online. Meanwhile my GitHub Skills exercise repo was created and hosted directly on GitHub where I opened and merged pull request online.

## Q3. Risk reduced by using a branch and pull request
Working on separate branch and merging through a pull request reduces risk of pushing broken or incomplete changes into main. Isolating PROFILE.md change kept main clean and stable while a work was in progress. Pull request also acted as a checkpoint where automated checks verified the update before merging.

## Q4. Commands that changed only my computer vs commands that changed GitHub
Local commands such as 'git init', 'git add', 'git commit', 'git switch', 'git merge', 'git branch -d', 'git restore' and 'git remote add' only modifies files and history on my PC. Inspection commands such as 'git status', 'git diff', 'git log' as well as 'git clone' and 'git pull' also did not alter remote repo. Only 'git push' uploaded my local commits to modify 'scm-lab-evidence' on Github. 

## Git Concepts Table

| Term | Definition |
| :--- | :--- |
| **Repository** | A project folder along with its complete .git version history and metadata tracking every recorded change. |
| **Working tree (working directory)** | The local folder of checked-out files that you actively view, create and edit on your computer. |
| **Staging area (index)** | An intermediate holding area where you select and prepare specific modified files to be included in the next commit. |
| **Commit** | A saved snapshot of your staged changes in the repository history accompanied by a unique ID, author, timestamp and message. |
| **Branch** | A lightweight, movable pointer to a specific sequence of commits that lets you isolate new work from the main codebase. |
| **Merge** | The operation of combining the commit history and file changes from one branch into another branch. |
| **Remote** | A hosted copy of a Git repository stored on a server used for backup and team synchronization. |
| **Push/Pull/Clone** | Push uploads local commits to repository, pull downloads remote commits into local branch and clone creates full local copy of an existing remote repository. |