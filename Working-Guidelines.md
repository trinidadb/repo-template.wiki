This team uses Trunk-Based Development (TBD) to ensure a streamlined and efficient workflow. This guide outlines the processes for feature development, tagging, merging, release management, and hotfixes. Adhering to these guidelines will ensure consistency and maintain the repository's integrity.

[TBD](https://trunkbaseddevelopment.com/) is a source-control branching model in which developers collaborate on code in a single branch called "trunk" (main/master) and resist any pressure to create other long-lived development branches by employing documented techniques.

<div align="center">
  <img src="https://github.com/user-attachments/assets/dc22998c-987f-47c2-b67e-4ba5b3724a92" alt="image" width="650" />
</div>

When working with TBD is very important tu use `--rebase` when pulling from master,`git pull --rebase origin master`. Using the `--rebase` flag makes sure that our local master’s history aligns with the remote. It also prevents any ugly merge bubbles.

# Steps to follow

1. To develop a feature, start creating a new branch.
1. Work on your feature, committing to this feature branch. Push the changes and create a pull request (PR).
1. Merge your feature into the trunk branch. Delete your feature branch.
1. Once enough features have been added, prepare your release.
1. Create a release branch and tag it.

## Branch naming conventions

* **Feature** : feature-{jira nº}/{3-5 word feature description}
* **Hotfix** : hotfix-{jira nº}/{3-5 word feature description}
* **Release** : release-{YYYY-MM-DD}

A new branch can be created running:

`git checkout -b <my-branch>`

## Tag convention

We will use **annotated tags** in this repo and we will use [semantic version](https://semver.org/) formatting (vX.Y.Z) to tag releases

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
We can then see the details of this tag by typing: `git show v1.0`

2. To push the tag: 
```shell
git push --tags origin master
```
1. To see the tags existing in the repo: 
```shell
git tag
```

By default, Git tags are not pushed to the remote repository. To push a specific tag: `git push origin <tagname>`, or you can push all tags with `git push --tags origin master`

## Dealing with merge conflicts

If when trying to merge the PR, you encounter a merge confilct because another developer already merged them changes, you should do the following:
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
> In this case `git rebase` allows us to temporarily remove any commits made on our branch, apply the missing commits from master onto our branch and then reapply our commits on top of them. This ensures that we’re keeping master’s commit history consistent across all branches. **During the rebase you might have to deal with conflicts, this is expected and unavoidable if there are changes**.

3. Now that our branch is up-to-date, you should re-test our branch, make any necessary changes and push to our remote.
```shell
git push origin <MY-BRANCH> -f
```
Since we have added new commits to our branch’s git history, we need to pass in the **-f flag**. This will allow git to overwrite the history of the remote branch. If we don’t do this Git will error out when it sees that the local and remote `<MY-BRANCH>` branch’s history differ.
