This team uses Trunk-Based Development (TBD) to ensure a streamlined and efficient workflow. This guide outlines the processes for feature development, tagging, merging, release management, and hotfixes. Adhering to these guidelines will ensure consistency and maintain the repository's integrity.

[TBD](https://trunkbaseddevelopment.com/) is a source-control branching model in which developers collaborate on code in a single branch called "trunk" (main/master) and resist any pressure to create other long-lived development branches by employing documented techniques.

<div align="center">
  <img src="https://github.com/user-attachments/assets/dc22998c-987f-47c2-b67e-4ba5b3724a92" alt="image" width="650" />
</div>

The TBD style used is going to be the one called ["Short-Lived Feature Branches (SLFB)"](https://trunkbaseddevelopment.com/styles/#short-lived-feature-branches). 

To implement TBD effectively, there should be a comprehensive suite of unit and integration tests to avoid introducing bugs and regressions in the trunk branch. **(WIP!!!)**

For more information about TBD you can reference:
* [Comparative of different branching strategies](https://medium.com/@sreekanth.thummala/choosing-the-right-git-branching-strategy-a-comparative-analysis-f5e635443423)
* [GitFlow vs TBD](https://www.toptal.com/software/trunk-based-development-git-flow)
* [Benefits of TBD](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development)
* [Beginners Guide to TBD from Statusno](https://statusneo.com/trunk-based-development/)
* [Beginners Guide to TBD from Nebulaworks](https://www.nebulaworks.com/insights/posts/trunk-based-development-for-beginners/)
* [**User Guide to TBD**](https://vostanazatyan.com/posts/tbd/tbd-or-trunk-based-development/)

When working with TBD is very important to use `--rebase` when pulling from master.
```shell
git pull --rebase origin master
```
Using the `--rebase` flag makes sure that our local master’s history aligns with the remote. It also prevents any ugly merge bubbles. For a visual representation of this process click [here](https://aulab.es/articulos-guias-avanzadas/92/el-comando-git-pull-en-git).

# Steps to follow

1. To develop a feature/fix/issue, start creating a new branch.
1. Work on your code, committing to this branch. Push the changes and create a pull request (PR). **Get the PR reviewed and approved (the automated CI will require you to do so)**.
> The sooner you open up a PR, the better, even if the PR isn’t ready yet (make sure to add WIP!). The more time the team has to discuss proposed changes and fixes, the higher the code quality will be. Reviewing small commits also facilitates the reviewer's job, so small, continuous, and constant reviews are encouraged.
3. Merge your code into the trunk branch. Delete your branch.
1. Once enough features have been added to the trunk, prepare your release.
1. Create a release branch. Deploy it in your testing environments.
1. Validate that there are no bugs in your release branch. If there are, introduce a hotfix. If the error is reproducible on main, then it should be fixed there and cherrypicked to release. 
1. When everything is ready tag your release branch and deploy it to production.

To see a very interesting conversation that happened on Reddit about the release process click [here](https://www.reddit.com/r/devops/comments/1ebi0e2/how_are_you_guys_dealing_with_github_monorepo/).

The process of developing a feature is as follows:

<div align="center">
  <a href="https://github.com/user-attachments/assets/572780ef-3e32-44e8-a92a-6bcf8f8096de">
    <img src="https://github.com/user-attachments/assets/572780ef-3e32-44e8-a92a-6bcf8f8096de" alt="image" height="650" />
  </a>
  <br />
  <em style="color: #a9a9a9;">Feature release in SBFL</em>
</div>

## Branch naming conventions

Four types of branches can be created by developers:

* **Feature** : feature/{jira nº}-{3-5 word feature description}
* **Bugfix** : bugfix/{jira nº}-{3-5 word feature description}
* **Hotfix** : hotfix/{jira nº}-{3-5 word feature description}
* **Release** : release-{YYYY-MM-DD}

Refer to this [link](https://nvie.com/posts/a-successful-git-branching-model/) to see the use of each branch, but have in mind that the workflow followed here is not TBD but GitFlow.

Feature branches should only last a couple of days. Any longer than two days, and there is a risk of the branch becoming a long-lived feature branch.

You should not keep a release branch alive for a series of major releases, as the only changes made to it should only come from cherry picks for bug fixes as found. The cherry picks should diminish to zero over time, and activity reconvene around a newer release branch.

A new branch can be created running:

```shell
git checkout -b <my-branch>
```

## Tag convention

We will use **annotated tags** in this repo and we will use [semantic version](https://semver.org/) formatting (vX.Y.Z) to tag releases.

### What are tags?
Git tags function as references that point to specific moments in a repository’s history. Typically used to mark versions of a project for release (e.g., v1.0, v2.0), a Git tag is akin to a static branch, maintaining a fixed position in the project’s timeline, unlike branches with a continuous history of commits.

There are two types of Git tags: lightweight and annotated.

1. **_Lightweight Tags_**: Simple pointers to a specific commit, lightweight tags lack additional information. They are useful for quick or internal references but lack the benefits provided by annotated tags.
	`git tag <tagname>`
1. **_Annotated Tags_**: Including additional metadata like the tagger’s name, email, date, and an optional message, annotated tags are recommended for public releases or significant milestones, providing a more complete project history.
	`git tag -a <tagname> -m "Your message here"`

### How to tag a commit for release

1. Standing on the master branch run: 
```shell
git tag -a v1.0 -m "Added first tag"
```
We can then see the details of this tag by typing: `git show v1.0`.

2. To push the tag: 
```shell
git push --tags origin master
```
1. To see the tags existing in the repo: 
```shell
git tag
```

By default, Git tags are not pushed to the remote repository. To push a specific tag: `git push origin <tagname>`, or you can push all tags with `git push --tags origin master`.

## Dealing with merge conflicts

If when trying to merge the PR, you encounter a merge conflict because another developer already merged their changes, you should do the following:
1. Update our local master branch.
```shell
git checkout master
git pull --rebase origin master
```
1. Grab the latest commits from our local master branch, and get them into our branch.
```shell
git checkout <MY-BRANCH>
git rebase master
```
> In this case `git rebase` allows us to temporarily remove any commits made on our branch, apply the missing commits from master onto our branch, and then reapply our commits on top of them. This ensures that we keep master’s commit history consistent across all branches. **During the rebase you might have to deal with conflicts, this is expected and many times unavoidable**.

3. Now that our branch is up-to-date, you should re-test our branch, make any necessary changes, and push to our remote.
```shell
git push origin <MY-BRANCH> -f
```
Since we have added new commits to our branch’s git history, we need to pass in the **-f flag**. This will allow git to overwrite the history of the remote branch. If we don’t do this Git will error out when it sees that the local and remote `<MY-BRANCH>` branch’s history differs.

## Cutting a Release

It is common for Trunk-Based Development Teams to create a release branch on a just-in-time basis (e.g. few days before the release, or at the end of the sprint). That becomes a stable place, given the developers are still streaming their commits into the trunk at full speed.
This release branch should not receive continued development work. Developers should not commit to the release branch.

```shell
git checkout master                    # checking out to our master branch
git pull --rebase origin master        # ensure that our local master is up-to-date with the remote master
git checkout -b release-YYYY-MM-DD     # create the release branch
git push origin release-YYYY-MM-DD     # push release branch to remote
```

Release branches provide more stability than master because we limit the commits that we push to them. We limit pushed commits by requiring all new commits to be added via a hotfix.

### Introduce a code fix in a release

The best practice for TBD team is to reproduce the bug on the trunk, fix it there with a test, and then cherry-pick it to the release branch.

Hotfixing is the only way new commits should make their way onto the release branch.

> **What’s hap­pen­ing when we run git-cherry-pick?**
> 	Git is fetch­ing the changes in the spec­i­fied com­mit and replay­ing them in the cur­rent branch. The com­mits are not removed from the source branch; they remain intact.
>  	Because this com­mit is being applied to a new branch and there­fore has dif­fer­ent con­tents it will get a dif­fer­ent hash than the source commit.
> 
 	
1. A new branch is created to develop functionality that fixes the problem in our release branch.
1. The new branch is then merged into master.
1. The commit/PR with the fix is cherry-picked onto our release branch.
1. Then we do:
```shell
git checkout release-YYYY-MM-DD                  # checkout to our release branch
git cherry-pick -m 1 -x <SHA>                    # cherry pick commit onto our release branch
git push origin release-YYYY-MM-DD               # update remote release with the new fix
```

Release branches are pretty stable because of our hotfix process. However, there still exists the possibility of someone pushing commits to them. This makes them unfit for production. We will need to reference immutable code. It is time to cut a tag from our release branch.

Cut a release by creating a tag on the release branch as follows:
```shell
git checkout release-YYYY-MM-DD
git tag -a -m "Releasing version 1.0.0" 1.0.0
git push origin --tags
```

## Releasing directly from tags instead of branch release
Releasing directly from a tag on the trunk is a decent optimization for many teams. **The release branch can be avoided completely**. If there is a bug in production and a branch is retroactively created from that tag, the patch release can happen from there. However, we are going to use the release branch approach.