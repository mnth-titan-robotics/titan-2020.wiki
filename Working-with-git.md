# Instructions

## Downloading to your computer
1. `git clone https://github.com/mnth-titan-robotics/titan-2020.git`

## Creating a new branch
1. Switch to master - `git checkout master`
1. Download all of the updates that have been made to master since you last used it - `git pull origin master`
1. Create your branch - `git branch foo`

## Writing robot code
1. Switch to the branch you want to work on - `git checkout foo`
1. Write code
1. Add any new files you created to be tracked by git - `git add .`
1. Commit your changes - `git commit -am "your commit message"`
1. Push your changes to GitHub - `git push origin foo`

## Creating pull requests (PRs)
1. Go to the [Branches page](https://github.com/mnth-titan-robotics/titan-2020/branches) for this repository
1. Find your branch - e.g. `foo` - and click "New pull request"
1. Click "Reviewers" and add everyone on this project as a reviewer. You can find the full list [below](#reviewers).
1. Click "Create pull request"

## Merging pull requests
1. Message the programming team on Slack to let them know that there is a PR up for review
1. When two people have approved your PR, click "Squash and merge"
1. Everyone who's working in other branches need to pull in the changes - `git pull origin master`

# Reviewers
* adrianantonmasloc
* bohdi00707
* kchenweijie
* kindelin