# Day 8 - Merging and Merge Conflicts

## What I learned

1. Learned why Git merging is used to combine work from different branches.
2. Understood fast-forward merges.
3. Understood three-way merges and how Git combines changes from two branches.
4. Learned what merge conflicts are and why they occur.
5. Practised identifying conflict markers: HEAD, separator and incoming branch markers.
6. Created and resolved a merge conflict manually.
7. Practised resolving a merge conflict using Antigravity IDE.
8. Used git merge --abort to cancel a merge safely.
9. Repeated an aborted merge and resolved the conflict.
10. Inspected the commit graph using Git history commands.

## Important Commands

- git merge branch-name: Merges the specified branch into the current branch.
- git status: Shows the current repository and conflict status.
- git add filename: Marks a resolved file as ready to commit.
- git commit: Completes a merge after resolving conflicts.
- git merge --abort: Cancels an in-progress merge.
- git log --oneline --graph --decorate --all: Displays the commit history graph.
- git push origin main: Pushes main branch commits to GitHub.

## Key Learning

Merging combines work from different branches. A merge conflict occurs when Git cannot automatically combine changes, such as when two branches edit the same line. Conflicts are resolved by choosing or combining the correct changes, removing conflict markers, staging the resolved file and committing the merge.
