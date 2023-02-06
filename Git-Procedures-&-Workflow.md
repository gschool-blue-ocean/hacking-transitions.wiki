
**NOTE:** *This page provides references and information concerning basic Git procedures & workflow*
#


![Image](https://user-images.githubusercontent.com/114496707/210635635-783dbe27-f1ef-4052-bbed-03a03353038e.png)


**Master Branch** - production level branch of the repo (main)

**Dev Branch** - an “alternate timeline” of the main (master) branch, development level branch where new features can be implemented into the dev environment

**Feature Branch** - an “alternate timeline” of the Develop branch, useful for creating new features without breaking the dev repo

**Branch Management** - only one person should update the master and dev branch

--------------------------------------------------------------------------------------

**Create New Feature Branch (LOCALLY)**

- git checkout -b [feature-name] (CREATES BRANCH LOCALLY)

**Push Feature Branch to Repo (ONLY WHEN FEATURE IS DONE)**

- git add .
- git commit -m “[message]”
- git push -u origin [feature-branch] (PUSHES BRANCH TO REPO)

**Pull Most Recent Branch Changes From Repo**

- git checkout [branch] (SWITCH TO BRANCH)
- git pull origin [branch]

**Update feature branch with dev branch changes**

- git checkout dev (SWITCH TO DEV BRANCH)
- git pull (UPDATE DEV WITH MOST RECENT REPO CHANGES)
- git checkout [feature-branch-name] (SWITCH TO FEAT. BRANCH)
- git merge dev (MERGE REPOS)


**Delete branch remotely**

- git push origin -d [branch name]

**Delete branch locally**

- git branch -d [branch name]

**See all branches (local and remote)**

- git branch -a

**Code Review**

- Readability
- Dependencies
- Review Happens Before Integration/Release
- Code styling, I.E. functional es6 components
- Testing

**Show Git Commit Log**

- “git log” (from branch of choice)
- “git log --oneline --graph” (alternate log view)
- In vim mode: “i” to edit message, then “esc”
- In vim mode: “:q!” + ENTER (quite and write)
- Exit vim mode (CNTRL + z) or (q)



**Reset Branch to Remote Origin or Pull Remote Repo that Doesn't exist locally**

- git reset --hard origin/[branch-name]


--------------------------------------------------------------------------------------

[Git Reset and Revert Commands](https://www.youtube.com/watch?v=ipav1TCV8BI)
