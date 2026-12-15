# Git Command Reference

## Inspecting Changes

### git diff
Displays changes that have not yet been staged.

### git diff --staged
Displays changes that have been staged and are ready to commit.

## Inspecting Commit History

### git log --oneline --graph
Displays a compact commit history with a graph.

### git show <commit-id>
Displays detailed information about a particular commit.

### git log -p <file>
Displays the history of changes made to a particular file.

### git blame <file>
Shows who last modified each line of a file.

## Ignoring Files

The .gitignore file specifies files and folders that Git should ignore.

Examples:

- .env
- __pycache__/
- node_modules/

Ignoring files helps prevent accidental tracking of sensitive information and unnecessary generated files.
