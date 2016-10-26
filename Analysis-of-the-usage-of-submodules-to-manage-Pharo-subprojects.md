This page describes some experiments done to evaluate the usage of submodules to work with Pharo. This evaluation is divided first in questions such as "how do we commit a change in a sub-package?". Each question then evaluates several scenarios. The output of each evaluation is the answer to some or all of these questions:

how easy is the scenario supported by submodules?
what are the steps to succeed in each scenario? (with the idea of automatizing it)
what are the conclusions or learnt lessons of the scenario/main question?
Very probably the chosen scenarios are not exhaustive enough but they may be at least significant for the many use cases of Pharo.

## Git sub module

[[Complete Evaluation Report|Git submodule evaluation for Pharo]]

Executive summary:

* what are the problems that we can have because of it?
  Well, if submodules are not well managed there are a lot of problems that can appear. Version inconsistencies, forgetting to commit stuff, maybe even broken repositories.

* does it lead to a more simple or complicated process?
   It's to my opinion equally complicated to what we have with monticello today. The main difference is that we have a lot of tools built on top of monticello, such as slices, and we will need to make our own for git.

* can it be (easily) automated?
  In my opinion and also talking with Pablo we think it could be automated really easily. First, it requires some extra git operations and discipline to enforce some order, but a tool can do that for us (check my link for specifics). Second it may require that we develop some tool to manage merges but we believe it's pretty straight forward.

* what about existing tool support (e.g., things that exist already in github)?
    The main drawback is that github is not prepared for this usage that we want to give. The magic github buttons "merge this pull request" will just not work because they are too simple and will lead to inconsistent submodule configurations. And I do not believe there is a way to cancel/remove those buttons . 

## Git sub tree

[[Complete Evaluation Report|Git subtree evaluation for Pharo]]