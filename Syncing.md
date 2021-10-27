# Syncing

For keeping your fork up to date I reccommend using [wei/pull](https://github.com/wei/pull). The app can manually and automatically update your forks if you're not used to or can't do `git` command lines.

- Go to <img src="https://prod.download/pull-18h-svg" valign="bottom"/> [Pull app](https://github.com/apps/pull)
- Select `Install`
- Select `Only select repositories`
- Open the drop-down list selection and select `ttTools`
- Click `Install`
- Finish installation

For checking installation and manually updating your fork

- Go to `https://pull.git.ci/check/${owner}/tttools` Replace `${owner}` with your GitHub username
- Check the status message, if it says `Success` you're all set up and the fork will now sync

Note: remove [pull.yml](/.github/pull.yml) if you want to manually sync with `Pull App` and the url mentioned above. The app is set to merge changes not hardreset so you don't need to worry about the app resetting your changes.

The program will automatically synchronize and update within ~3 hours when there is an update in the upstream branch.
