### Welcome to the **GitHub-Markdown** wiki!
# Basic Commands

## `git clone`
`git clone` is used to create a copy of a specific repository or branch within a repository.

## `git commit`
`git commit` creates a commit, which is like a snapshot of your repository. These commits are snapshots of your entire repository at specific times. You should make new commits often, based around logical units of change. Commits are the building blocks of "save points" within Git's version control.

## `git pull` 
`git pull` updates your current local working branch, and all of the remote tracking branches. It's a good idea to run git pull regularly on the branches you are working on locally.

Without `git pull`, (or the effect of it,) your local branch wouldn't have any of the updates that are present on the remote.

## `git push`
`git push` uploads all local branch commits to the corresponding remote branch.

`git push` updates the remote branch with local commits. It is one of the four commands in Git that prompts interaction with the remote repository. You can also think of git push as update or publish.

By default, `git push` only updates the corresponding branch on the remote. So, if you are checked out to the master branch when you execute `git push`, then only the master branch will be updated. It's always a good idea to use git status to see what branch you are on before pushing to the remote.

### `git pull` and `git fetch`
`git pull`, a combination of `git fetch` + `git merge`, updates some parts of your local repository with changes from the remote repository. To understand what is and isn't affected by git pull, you need to first understand the concept of remote tracking branches. When you clone a repository, you clone one working branch, master, and all of the remote tracking branches. git fetch updates the remote tracking branches. git merge will update your current branch with any new commits on the remote tracking branch.

`git pull` is the most common way to update your repository.

However, you may want to use `git fetch` instead. One reason to do this may be that you expect conflicts. 

***
## `git status`
`git status` only outputs information, it won't modify commits or changes in your local repository. When in doubt, run git status. This is _always_ a good idea. 
***
## RESOURCES:
[https://github.com/git-guides/](https://github.com/git-guides/)


