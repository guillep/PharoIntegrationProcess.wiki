## Synchronizing the development branch

Pharo is managed in branches:
 - **master** branch keeps latest stable release (from 7.0)
 - **development** branch keeps latest development changes

In your fork, you should keep a copy of the same branches, plus one branch for each ongoing pull request you have. On other words, having a copy of the branches in the Pharo repository means that you have to synchronize your repository from time to time, so they have the same commits. This can be easily done in a couple of git/iceberg operations.

1. switch your current branch to development
2. pull from the development branch in the pharo remote
3. push your development branch to your remote fork

If you do it from iceberg, remember to set up your default pull/push remotes (remotes tab).

In the command line, this is equivalent to:

```bash
$ git checkout development
$ git pull [PHARO_ORIGIN] development
$ git push [FORK_ORIGIN] development
```
If you don't remember you remotes from the command line, you can do:

```bash
$ git remotes -v
```

## If you mistakenly committed to development

You should generally not commit to development. All commits into development should be included via pull requests. However, it may happen that you commit in your development branch by mistake. This causes some confusion in git because it will ask you to merge your local branch with the remote ones before committing and so on... Several solutions are possible for this:

### Alternative 1 - Throw everything

If you did not push your commit to your remote fork, and you have no changes that you want to keep, you can throw away your repository directory and clone again.
### Alternative 2 (expert): you can manually rebind your branch to the commit that should be.
  - Check pharo repository for its latest commit id. This is the commit id that you should use.
  - Check out that commit in your repository
```bash
$ git checkout development
$ git reset --hard [THE_COMMIT_ID]
```
  - if those _erroneous_ commits had important important changes, you can put them in a separate branch before reverting them:
```bash
$ git checkout development
$ git branch backup_branch #Create a new branch from this point
$ git reset --hard [THE_COMMIT_ID]
```