This page describes some experiments done to evaluate the usage of different alternatives such as submodules and subtrees to manage Pharo sources. This evaluation is divided first in questions such as "how do we commit a change in a sub-package?". Each question then evaluates several scenarios. The output of each evaluation is the answer to some or all of these questions:

* how well is the scenario supported?
* what are the steps to succeed in each scenario? (with the idea of automatizing it)
* what are the conclusions or learnt lessons of the scenario/main question?

Very probably the chosen scenarios are not exhaustive enough but they may be at least significant for the many use cases of Pharo.

## Briefly: why this evaluation?

Let's consider two separate projects hosted in git, where one requires the usage of the other. We will call the first repository as ''parent'' and the second one as ''child''. The usual scenario would be to load ''child'' as a dependency. However, it may happen that ''parent'' needs to use code from ''child'' and they kind of co-evolve.

We could imagine a simple solution for this as having a clone of ''parent'' and making a clone of ''child'' inside. However, when we commit ''parent'' we want that the **link** between ''parent'' and ''child'' is still respected. If we load ''parent'' in a separate machine, we want that this parent is using the exact version of ''child'' that was used during commit.

This kind of management of git repositories inside git repositories are in theory _eased_ by git tools such as submodules or subtrees.

## Git sub module

### In a nutshell: What are git submodules?

Using git submodules, the ''parent'' has a reference (repo url + SHA1 of the commit) to the version of ''child'' that corresponds to him. This means that ''parent'' and ''child'' evolve separately: They need to be committed, pulled and pushed independently.

### Evaluation

The full evaluation can be found in here: [[Complete Evaluation Report|Git submodule evaluation for Pharo]].

However, here is an executive summary for lazy ones:

* what are the problems that we can have because of it?
  Well, if submodules are not well managed there are a lot of problems that can appear. Version inconsistencies, forgetting to commit stuff, maybe even broken repositories.

* does it lead to a more simple or complicated process?
   It's to my opinion equally complicated to what we have with monticello today. The main difference is that we have a lot of tools built on top of monticello, such as slices, and we will need to make our own for git.

* can it be (easily) automated?
  In my opinion and also talking with Pablo we think it could be automated really easily. First, it requires some extra git operations and discipline to enforce some order, but a tool can do that for us (check my link for specifics). Second it may require that we develop some tool to manage merges but we believe it's pretty straight forward.

* what about existing tool support (e.g., things that exist already in github)?
    The main drawback is that github is not prepared for this usage that we want to give. The magic github buttons "merge this pull request" will just not work because they are too simple and will lead to inconsistent submodule configurations. And I do not believe there is a way to cancel/remove those buttons . 

## Git sub tree

### In a nutshell: What are git subtrees?

Using git subtrees, ''parent'' has a copy of ''child''. Changes in ''child'' can be committed altogether with parent ones. This means that both ''parent'' and its copy of ''child'' evolve together. But the copy of ''child'' evolves separately from its original repository. It works as we have a **fork** of ''child'' inside parent''

### Evaluation

The full evaluation can be found in here: [[Complete Evaluation Report|Git submodule evaluation for Pharo]].


[[Complete Evaluation Report|Git subtree evaluation for Pharo]]