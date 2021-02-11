# Branch-on-Feature

This page describes a simple workflow called branch-on-feature, which we will be using for TeamGroove. It is a basic technique that can be used on its own or even as part of a bigger, more elaborate workflow such as [gitflow](https://nvie.com/posts/a-successful-git-branching-model/). 

The key idea is that we have a long-lived integration branch, which might be called something like `develop`. The team members iteratively implement user stories onto that central branch, so the project history can be seen as a series of changes on this branch. And in this approach, each user story gets implemented in its own short-lived branch like this:

 1. **SELECT**: The developer picks a feature or user story to implement.
 2. **BRANCH**: They branch from `develop` to create a new branch - called a feature-branch. 
 3. **IMPLEMENT**: Then they make the changes they need to in the feature-branch to implement the user-story.
 4. **REVIEW**: The changes are then reviewed and tested by some other team members - usually via a so-called pull request. This might trigger off several rounds of bug fixes.
 5. **MERGE**: Once the team is happy, the feature-branch is merged into the `develop` branch - usually by 'completing' the pull request in a web browser. The feature-branch is usually discarded at this point.
 6. **DONE**: And when the feature has made it onto the integration branch, the user story is done.

-------------------
GOT HERE - TO BE CONTINUED

## Practical Considerations



They need to take care at this point because other team members have made changes too. To do this they go through the following merge-process:
    - One team member takes the lead and switches to the feature-branch
    - Then they pull from the `develop` branch to bring it up to date and to see if there are any merge conflicts or other problems
    - They fix up any problems and repeatedly pull-and-fix until all the problems are fixed
 5. They then complete the pull-request, usually by clicking a button on a web page, which will perform the merge on the central server. 
 6. Finally they switch to the `develop` branch and bring their local version up to date with a fast-forward.



We usually name a feature branch in a way that gives it some context e.g. `v0.1/123_new_drop_downs` might mean it is a contribution for the `v0.1` milestone, it implements the user-story with id `123` and called `New Drop Downs`. 




