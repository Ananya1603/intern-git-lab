# Day 5 - Undoing Mistakes Safely

1. Edited tea.txt and used git restore tea.txt to discard the temporary change and recover the last committed version.
2. Staged coffee.txt using git add and used git restore --staged coffee.txt to unstage it without losing the changes.
3. Created a commit with an intentional spelling mistake and corrected the latest commit message using git commit --amend.
4. Created an incorrect lemonade ingredient commit and used git revert to reverse it while preserving the original commit in history.
5. Used git stash to temporarily save unfinished changes in tea.txt, committed another task, and restored the unfinished work using git stash pop.
6. Used git reset --soft HEAD~1 to undo the latest local commit while keeping its changes staged, then recommitted the changes.

## Key Learnings

- git restore discards uncommitted file changes.
- git restore --staged removes files from staging without deleting edits.
- git commit --amend corrects the latest local commit.
- git revert safely reverses a commit by creating a new commit.
- git stash temporarily saves unfinished work.
- git reset --soft moves the branch backwards while retaining staged changes.

