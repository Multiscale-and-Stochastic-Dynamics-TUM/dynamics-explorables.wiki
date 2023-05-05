For a detailed tutorial about Git Workflows check [https://www.atlassian.com/git/tutorials/comparing-workflows](https://www.atlassian.com/git/tutorials/comparing-workflows).

The last website you will need about git: [https://ohshitgit.com/](https://ohshitgit.com/)

The github structure is as follows:

- There is a main branch main and a develop (dev) branch
- The only branch that can be merged against main is develop
- Each new branch should be created with the name `feature_XXXX` (for instance, `feature_4521`) and it should be assigned to a task with the same identifier number
- Each new branch should be created from develop
- To create a new branch use `git checkout -b 'new_branch_name'`. After creating the new branch, it must be pushed with `git push -u origin 'new_branch_name'`
- After all the changes in a branch are done, it must be merged via creating a pull request directly in Github

## Usefull git commands

- `git status` to check the current branch and visualize new and modified files
- `git checkout 'branch_name'` to change the current branch (use the flag `-b` to create a new branch in case it does not exist)
- `git add 'file_name'` to add a new file (use the flag `-A` to add all the files in the current directory)
- `git commit -m 'message explaining the commit'` to commit with an explanatory message
- `git push` to push all the local commits into the repository
- `git log --graph --oneline --all` to visualize an abbreviated version of the graph in the terminal (for the non abbreviated version, use `git log --graph`).


> ⚠️ **WARNING!**
> 
> Only push things to GitHub when you are sure that everything is correct!
> It is not a problem to make a mistake in the local repo, but once this mistake is pushed, it is hard to remove it from GitHub. It was cread > specifically for not removing things.