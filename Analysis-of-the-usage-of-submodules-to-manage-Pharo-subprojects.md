# Submodule evaluation

This page describes some experiments done to evaluate the usage of submodules to work with Pharo. This evaluation is divided first in questions such as "how do we commit a change in a sub-package?". Each question then evaluates several scenarios. The output of each evaluation is the answer to some or all of these questions:
* how easy is the scenario supported by submodules?
* what are the steps to succeed in each scenario? (with the idea of automatizing it)
* what are the conclusions or learnt lessons of the scenario/main question?

Very probably the chosen scenarios are not exhaustive enough but they may be at least significant for the many use cases of Pharo.

## Briefly: what is a git submodule?

Let's consider two separate projects hosted in git, where one requires the usage of the other. We will call the first repository as ''parent'' and the second one as ''child''. The usual scenario would be to load ''child'' as a dependency. However, it may happen that ''parent'' needs to use code from ''child'' and they kind of co-evolve.

We could imagine a simple solution for this as having a clone of ''parent'' and making a clone of ''child'' inside. However, when we commit ''parent'' we want that the **link** between ''parent'' and ''child'' is still respected. If we load ''parent'' in a separate machine, we want that this parent is using the exact version of ''child'' that was used during commit.

This kind of management of git repositories inside git repositories is _eased_ by git submodules.

### How does git submodules work?

In a nutshell:

* ''parent'' and ''child'' evolve separately. They need to be committed, pulled and pushed independently.
* ''parent'' will only keep two things about ''child'': what was the commit used and what is the repository it came from. It will need this information for reconstructing in a reproducible way ''parent''.

## Setup of the environment

The main setup of the evaluation will be a ''parent'' repository that will contain a ''child'' repository as submodule. For most of the questions (e.g., commit, push, pull) it is enough having both of them as a git repository in your github user. Pull requests will require some extra work: for example, with @tesonep we created a fork of the repositories in each his own github account to emulate the real use case where people will want to change things in Pharo.

1. Create a parent repository (e.g., pharo)
```bash
# in https://github.com/guillep/Submodule_experiment_parent
git clone git@github.com:guillep/Submodule_experiment_parent.git
```

2. Create a child repository (e.g., glamour)
```bash
# in https://github.com/guillep/Submodule_experiment_child
git clone git@github.com:guillep/Submodule_experiment_child.git
```

3. Install child as submodule of parent
```bash
# in https://git-scm.com/book/en/v2/Git-Tools-Submodules
git submodule add git@github.com:guillep/Submodule_experiment_child.git
# this will add a .gitmodules file and clone the child repository
git commit -m "message"
```
  Check for resulting repository:
    https://github.com/guillep/Submodule_experiment_parent/tree/100c67d15ca037680044e30f70b0fc75cd6f5143


## Q1: How to publish (commit & push) changes?

### Scenario 1: Change parent but not child

This simple (the simplest) scenario just changes the parent without modifying the child project.

```bash
#in parent directory
touch newfile
git add newfile
git commit -m "test"
git push
```

Committing and pushing from parent works as usual. No extra work is required. The relationship between parent and child still works ok.

### Scenario 2: change child but not parent. Try add and commit from parent

This scenario checks wether add and commit operations work recursively or not in submodules. For that we create and add a file in the child submodule:

```bash
cd Submodule_experiment_child
touch newfile2
```

However, going to the parent and checking `git status` will show that the parent knows that the child has untracked changes but he cannot tell what they are or what to do with them.

```bash
cd ..
git status #=> says submodule has untracked changes only
```

Moreover, git add from the parent does not propose files to add:

```bash
git add ... #=> does not propose anything
```

Then we proceed to add the file from the submodule:

```bash
cd Submodule_experiment_child
git add newfile2
```

Then we go back to the parent and check the status again to see that git will still not see changes in child, not propose us to commit anything.

```bash
cd ..
git status
```

Finally, we can go back to the child, commit the file. Trying to push the change from the parent will push nothing, so we need to push the child separately.

```bash
cd Submodule_experiment_child
git commit -m "test"

cd ..
git push # => Nothing!

cd Submodule_experiment_child
git push
```

This push will effectively change the child project, and we will be able to see it in e.g., github's UI.

This shows that child behaves as a normal git repository, and that it evolves separate from parent. Moreover, add, commit and push operations are not recursive in submodules.

### Scenario 3: Change child but not parent. Then commit and push child and check parent.

This scenario evaluates what happens to the parent project if we add, commit and push a submodule.

We start from where scenario 2 stopped: a file was committed and pushed in child repository. We saw that the child is seen by git as a normal repository. It does not really show any relationship about the parent. This will create a normal commit in the child repository.

We saw that the child's github's UI sees the pushed change. However, checking the github's UI of the parent will show that the parent still refers to the older version (commit) of the child. To fix this, we have to create a commit in parent to "update it to the newer version of the child".

```bash
# in parent
git add Submodule_experiment_child
git commit -m "updated submodule"
git push
```

This happens because git keeps in parent a configuration of the exact version of the submodules it needs. Without this, git could not ensure that reloading a project could be reproducible.


### Scenario 4: change child but not parent. Commit child but not push it, push parent

This scenario evaluates what happens in the exact inverse of scenario 3. That is, we commit the child but not push it to the remote scenario. Then we commit the new _configuration_ of the parent, pointing to the new child's commit, and we push it. This should create an inconsistent configuration.

```bash
cd Submodule_experiment_child
git add newfile3
git commit -m "commit child push parent"

cd ..
git add Submodule_experiment_child
git commit -m "updated submodule that is not yet pushed"
git push
```

This will push only parent! And parent will will depend on a commit that is not yet published (pushed). If we go to github's UI and click on the parent submodule, we will get a 404 error because the commit we are pointing to does not exist in github (but on our local machine).


### Q1 General Conclusion

Since submodules evolve separately, git operations are not submodule recursive (by default), and that the parent git repository keeps a configuration of the exact used commits, managing a project with submodules implies that:
1. changes in children should be commited and pushed before parent.
2. then all submodules should then be "added" in parent and committed and pushed.

If it is not done in such way, repositories may be inconsistent and point to non-existent commits.

## Q2: How to get (clone) a repository?

- Scenario 1: clone latest version
    git clone git@github.com:guillep/Submodule_experiment_parent.git parent2
    git submodule init
    git submodule update #=> Careful! submodule does not know its branch and will work on detached commit! need to re-checkout branch?

- Scenario 2: clone specific (older version) should clone correct child
    git clone ... or git init, fetch, pull...
    git reset --hard 100c67d15ca037680044e30f70b0fc75cd6f5143

    git submodule init
    git submodule update #=> Careful! submodule does not know its branch and will work on detached commit! need to re-checkout branch?

- Scenario 2: clone parent whose child commit has not been pushed!
    #commit but not push child
    touch newfiletopull
    git add newfiletopull
    git commit -m "newfiletopull"
    
    cd ..
    git add Submodule_experiment_child
    git commit -m "updated submodule that is not yet pushed"
    git push

    #clone in new folder
    git clone git@github.com:guillep/Submodule_experiment_parent.git parentBadChild
    cd parentBadChild
    git module init
    git module update #=> cannot checkout!

 *** Conclusion
   Getting a repository with submodules requires some extra actions:
     - submodule init and update
     - also this fetches a specific commit and is not aware of branches


How to update (pull/merge) changes?

- Scenario 1: change parent from a separate location and pull parent
    #in parent in a second cloned repository
    touch newfiletopull
    git add newfiletopull
    git commit -m "newfiletopull"
    git push

    #in parent in first repository
    git pull

- Scenario 2: change child from a separate location, commit and push parent and pull parent
    #in child in second cloned repository
    touch newfiletopull
    git add newfiletopull
    git commit -m "newfiletopull"
    git push

    cd .. #go to parent
    git add Submodule_experiment_child
    git commit -m "updated submodule"
    git push

    #in parent in second cloned repository
    git pull
    git status #=> detects that parent depends on child commit that has to be pulled
    git submodule update #=> Careful! submodule does not know its branch and will work on detached commit! need to re-checkout branch?

- Scenario 3: change child independently of parent pull in parent
    #in child in second cloned repository
    touch newfiletopull
    git add newfiletopull
    git commit -m "newfiletopull"
    git push

	#in parent in second cloned repository
	git status #=> does not realize changes in child. This is normal
    git pull #=> does nothing
    git submodule update

    #go to child and pull
    cd Submodule_experiment_child
    git pull

    #need to update parent
    cd ..
    git add Submodule_experiment_child
    git commit -m "update submodule"
    git push

How to branch?

- Scenario 1: create branch in parent
    #in parent
    git checkout -b test
    cd Submodule_experiment_child
    git branch #=> still in master. Normal

- Scenario 2: create branch in child
    cd Submodule_experiment_child
    git checkout -b test
    
    #go to parent
    cd ..
    git status #=> no changes! links between submodules are commit based, no branch based!


How to pull request?
- Scenario 1: pull request parent
    Making a pull request on the parent will not "grag over" changes in childs.
    Actually it will just drag "pointers to the childs" but when doing `git submodules update` it will fail, as if the submodules commit were not pushed. This happens because they were pushed but in the repository of the one that made the pull request, but the repository that is pulling does not have any knowledge of where it is.

   * Option 1: pull request child and parents.
     Then the parent pull request will fail until the childs are integrated.
     Actually it does not fail, but it cannot build, because submodules cannot be updated, because commits cannot be found.

   * Option 2: pull requrest parent only and build some infrastructure to support it.
     Then at validation and integration time, two things should be done:
        - first should take from the pull request the list of changed submodules
        - then a merge should be done from the remote repository into each submodule. How to match each submodule should be done by convention as we do not have any extra information in the pull request.
        - once all submodules are merged, validation can take place, or a new integration can take place by committing and pushing first all submodules, then parent