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

## 6. Inspecting Git History

Git provides several commands to understand how a project has changed over time.

- git log --oneline --graph displays a compact graphical history of commits.
- git show <commit-id> displays the details of a particular commit.
- git log -p README.md displays the changes made to README.md across its history.
- git blame README.md identifies the last commit responsible for each line.

These commands help developers understand when changes were made, what was modified, and who modified each line.

## 7. What I Learned

I learned that Git is not only used to save project versions. It also provides tools to inspect, understand, and trace changes.

Reviewing changes before committing helps avoid mistakes, while meaningful commit messages make project history easier to understand.
