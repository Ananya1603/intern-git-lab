# Day 4 - Inspecting Changes and Git Best Practices

## 1. Viewing Changes

Git provides commands to inspect modifications before committing them.

- git diff displays unstaged changes.
- git diff --staged displays staged changes.

These commands help verify changes before saving them in the repository.

## 2. The .gitignore File

The .gitignore file tells Git which files and directories should be ignored.

Examples include:

- .env
- __pycache__/
- node_modules/

I created a .gitignore file and added these rules.

I also created a dummy .env file to test whether Git ignored it. The file did not appear as an untracked change in git status.

## 3. Writing Good Commit Messages

A good commit message should:

- Be short and meaningful.
- Describe the change clearly.
- Use imperative wording.
- Represent one logical change.

Examples:

- Add Git command reference notes
- Update README documentation
- Fix login validation

## 4. One Commit, One Logical Change

A commit should represent one meaningful unit of work.

Separating unrelated changes makes project history easier to understand and maintain.

## 5. Day 4 Practical Work

During this practical exercise, I:

- Created a .gitignore file.
- Tested ignored files.
- Updated the README.
- Created a Git command reference.
- Practised git diff and git diff --staged.
- Used meaningful commit messages.
