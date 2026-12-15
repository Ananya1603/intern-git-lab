# Day 3: Version Control and the Three Areas of Git

## What I learned

Today I learned how Git tracks changes and stores project history.

Version control helps developers maintain different versions of a project and understand what changes were made.

## The three areas of Git

1. Working Directory:
   This is where I create and edit files. Git can detect changes here.

2. Staging Area:
   This is where I select the changes that I want to include in my next commit.
   I use git add to move changes into this area.

3. Repository:
   This stores the permanent history of commits.
   I use git commit to save changes.

## Practical work

I created a separate Git repository named recipes.

I created three recipe files:
- tea.txt
- coffee.txt
- lemonade.txt

I practised creating and editing files and saving the changes through five separate commits.

## Commands practised

- git init: Initialise a Git repository.
- git status: Check the current state of the repository.
- git add: Stage changes.
- git commit: Save staged changes.
- git log --oneline: View commit history.

## Observations

Before git add, newly created files appeared as untracked files.

After git add, the files appeared under changes to be committed.

After git commit, the working tree became clean.

## What I understood

git add and git commit perform different functions.

git add selects changes for the next commit, whereas git commit saves those staged changes into the repository history.

The staging area allows developers to choose exactly which changes should be included in a commit.
