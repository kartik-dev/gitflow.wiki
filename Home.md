Title: Gitflow and Code Reviews
Date: 2017-05-18
Category: Wiki
Authors: Gerrit Gruben
Tags: Git, Workflow, Team, Code Reviews
Slug: gitflow_and_code_reviews
Summary: How to use the Gitflow workflow together with Github and an explicit code review process. Presented in a concise manner for the purposes of a *distributed* and medium-sized team of data scientists.

# Introduction
As a team becomes larger and more people are committing to the same repository, more coordination is required.
Usually, given no organizing, team members push their commits separately onto the master branch. This quickly becomes
chaotic, as commits are interleaved independently of their purpose (e.g. the feature that is being developed) in the log, *making the git log absolutely unreadable*. Another problem is that conflicts and merges are become more common and clump the log even further.

<div align="center">
  <img src="images/world-wide-software-development-pictofigo.png" height="250pt" />
</div>

The common solution is to perform the development of *non-public* feature branches, while the main branches (such as the *master* or even a *develop* branch) are protected from direct pushes. In order to integrate the results of the feature branch into the main branches a pull request (*PR*) is started. 

On many Git interfaces, such as [Github](https://www.github.com) or [Gitlab](https://gitlab.com), PRs are displayed on a repository's (or a project's) site separately. These *PR interfaces* often includes ways to investigate the changes done by the PR in question and resolve any issues that stand in the way of merging the commits into the main branch. The PR can be discussed, modified, and voted one. Most importantly, *everything is documented for later investigation*.

During the PR process more changes can be pushed onto the feature branch and included in the PR (think of these as *patching*). Depending on the team's decision making process the PR is accepted or denied. An accept will cause the PR to be merged into the target branch (which is usually a public main branch). Usually, *code reviews* are included in the process of merging PRs onto the main branches. _Note: There are never silver bullets in processes involving humans. Every team has its own riches of facettes of interactions resulting from the diversity of personalities and outer influences involved. Get rid of your biases and listen to your reason (and other members of your team including the quite ones)!_

<div align="center">
    <img src="images/no-silver-bullet.png" height="250pt" />
</div>

The next three sections discuss (1) how to use Git to adjust your project's workflow (*gitflow*), (2) how to use the PR interface of Github, and (3) clarify what code reviews are and how it can possibly integrated into a team's workflow.

# Gitflow

In the standard workflow there is one origin/master branch and every developer *rebases* the changes of others on top of his local branch just before pushing onto the repository (this means the changes of the others are put *before* the new changes in the local commit log). If conflicts arise, developers merge *locally* which results in an additional merge commit that gets added on top of the commit list.

<div align="center">
    <img src="images/git_merge_conflict.svg" />
</div>

This approach is perfectly fine, especially for small, co-located teams. In fact, this is how the development model looked like in the Subversion (SVN) era. However, this work-flow does not make use of the distributed nature of Git and usually has a bloated commit log. The reason is that people tend to push intermediate work on master, and once that has been done the commits can only be squashed together with a _forced_ push, which should always be avoided (as *everything* could be screwed up in the worst-case scenario).

*Gitflow* now adds two ideas. First the introduction of *feature branches*, which are *non-public* branches developers push on, and second an in-between develop branch, so that work can be shared between feature branches - think an urgent bug fix for instance. The additional develop branch is also often used to deploy a test replica via the CI system. As we are focusing on code reviews, we leave out deployment topics.

<div align="center">
    <img src="images/git_feature_branch_2.svg" />
</div>
## Feature branches

*Feature branches* are light-weight branches created from another branch, with the rule that only people working on the related feature are supposed to push onto the branch and shall not pull from it. These branches are usually linked to one task (or story in *agile lingo*), which is reflected in the naming.

<div align="center">
    <img src="images/git_feature_branch.svg" />
</div>

Create new local branch that bases of the currently *locally* active branch,

        $ git checkout -b new_feature_branch 

Push to new_feature_branch on the origin,

        $ git push -u origin new_feature_branch
        
Now a `git push` suffices to push the recent changes. *Hint: do this before opening a PR*. A shortcut button appears on Github, looking as such:

<div align="center">
    <img src="images/github_recent_push.png" />
</div>

The pull request itself is best be done via the Github interface. If you want to clean up your local branches you can list them with `git branch` and deleted with `git branch -d <branch_names>`. The remote repository can be cleaned up via the Github interface. Some teams prefer to toggle the option to remove the source branch in pull requests.
# Pull Requests on Github

Best presented live.

It is a good idea to clean up the commit log of the feature branch *before* adding the PR to Github. Carefully check whether the PR's page shows the important information you want to convey to the reviewers. For example, is it clear what you have solved? Which decision you have made in the process of solving occurred problems?

## Protecting Branches

By default no branch is protected from *anybody* doing _force pushes_ onto branches on Github. Literally everyone is able to change everything: for instance, painting [gitfitis](https://github.com/gelstudios/gitfiti) onto the Git history for "the lulz".

Under the "settings > branches" section of a repository, branches can be protected from force pushes. Additionally, in the following setting nobody is able to directly push at all. It is wise to only allow zero to two people to push onto the master directly.

![github-branch](images/github_branch_settings.png)

This way, all changes have to be submitted via PRs. If you want to inspect a project's history you can inspect the PR that added a specific feature.

## The interface

Github has a natural integration for PRs. Pull requests are listed onto a separate tab in the projects, which also allows you to search for certain criteria and list the open ones. They do also show in your contribution history.

![github_history_pr](images/github_history_pr.png)

Each PR has an own view that collects all important data in a self-explanatory way.

![github_pr](images/github_pr.png)

# Code Reviews

The term *code review* - at least these days - refers to the process of evaluating a proposed change in the form of a commit (also called *postcommit review*) or a PR into the repository by one or more *reviewers*. Sometimes this includes a decision process as to whether to accept a PR or not, but always it leads to inspection and discussion of the changes.

<div align="center">
  <img src="images/team_code_review.jpg" height="250pt" align="center" />
</div>

Historically, by *code review* people also referred to a team wide process, where developers present their code to a wider audience (usually the whole team) - often line by line - which usually led to meetings that are at best useful to define the meaning of the word "pedantic". In modern terminology this is known as *code walkthroughs* and often used for onboarding new team members in a form of person-to-person knowledge transfer.


The advantages of code reviews on PRs are the improvement of code quality, more homogeneity of the code-base, on-the-fly documentation of decision making, and knowledge transfer within the team. The improvement of quality does not only come from building in the comments of not always more knowledgeable members of the team, but of the psychological pressure on the author of the PR, who will try to clean up his changes both in terms of content and the commit history.

Disadvantages are possible arising team conflicts, waste of time if the pros are not really needed, and an increase of complexity of the team's processes and tools involved. *Ask yourself the question: If code reviews show that your team members cannot communicate respectfully and productively with each other, is the code review itself the problem or a dysfunction of the team itself? There is also worth in exposing issues - to be able to fix them.*

<div align="center">
  <img src="images/bad_teams.jpg" height="250pt" align="center" />
</div>

Tips for reviewing:

- Politeness is inexpensive, use it in abundance.

<div align="center">
  <img src="images/code_reviews_polite.png" height="300pt" />
</div>

- Ask yourself: is your comment *value adding* from the perspective of the team's success?

- Think about adding clarifications to the documentation *in the code* (*Do not Repeat Yourself - DRY*).

- When you are the person performing the PR, do not feel insulted and be patient with the reviewers. Just think of yourself: did you always understood your code $n$ weeks later?

- Both as a reviewer and author of code reviews: *Go in with the expectation to learn something new*.

<div align="center">
  <img src="images/positive_code_review_1.jpg" width="40%" />
  <img src="images/positive_code_review_2.jpg" width="40%" height="250pt" />
</div>

Hopefully, you will find code reviews as a *rewarding* and *positive* experience.
# Sources

1. [Github](https://www.github.com)

2. [Gitlab](https://gitlab.com)

3. [Code Reviews vs. Pull Requests](https://www.youtube.com/watch?v=6qKpbWyb6tg&list=PLkjDQM3NO4sRcwDHZAwYV63qUwET5W8Mp)

4. [Code Review on Github (short!)](https://www.youtube.com/watch?v=HW0RPaJqm4g&list=PLkjDQM3NO4sRcwDHZAwYV63qUwET5W8Mp&index=1)

5. [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows)