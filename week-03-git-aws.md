# Week 3: Git and AWS

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-3-git-aws-lab.html>

## Concise description

Launch and administer Amazon Linux 2023 EC2, then learn local Git history, branches and merges, GitHub authentication/remotes, independent-history integration, conflict resolution, and pull-request collaboration.

Use `t3.micro`, the downloaded `.pem` key, and SSH source **My IP**, not world-open port 22. Restrict work to Learner Lab-supported regions (`us-east-1` or `us-west-2`) and stop/delete billable resources afterward.

## Challenge 0: Explore a local Git repository

**Goal.** Configure Git, create `my_project`, commit files on `main` and `new_feature`, switch snapshots, merge both directions, and inspect the graph.

```bash
sudo yum install git -y
git config --global user.name 'Your Name'
git config --global user.email 'you@example.com'
git config --global init.defaultBranch main
mkdir my_project && cd my_project
git init
git branch -m main
touch file2.py file3.py
echo 'print("Hello")' > file2.py
echo 'print("Bonjour")' > file3.py
git add . && git commit -m 'Add initial Python files'
git checkout -b new_feature
touch file4.py file5.py
git add . && git commit -m 'Add feature files'
git checkout main
git merge new_feature
echo 'This is pretty new content' > file6.py
git add . && git commit -m 'Add file6.py'
git checkout new_feature
git merge main
git log --graph --decorate --oneline --all
```

Switching branches updates the working tree to that branch's committed snapshot. `.git` stores repository metadata; staging selects the next snapshot.

**Alternative.** Modern `git switch -c new_feature` is clearer, but `checkout` matches the tutorial and old documentation. Rebase creates linear history but the challenge teaches merges.

## Challenge 1: Work with a remote GitHub repository

**Goal.** Publish existing branches, practise pull/change/push, switch from HTTPS/PAT to SSH, create `feature-login`, deliberately conflict with `main`, resolve, and verify history.

```bash
git checkout main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
git checkout new_feature && git push -u origin new_feature
```

Prefer a fine-grained, repository-scoped Contents read/write PAT. The page's broad classic scopes such as `admin:org` and `delete_repo` are unnecessary and dangerous.

SSH setup:

```bash
ssh-keygen -t ed25519 -C 'you@example.com'
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub        # add only this public key to GitHub
ssh -T git@github.com
git remote set-url origin git@github.com:<user>/<repo>.git
```

Conflict exercise:

```bash
git checkout -b feature-login
echo "console.log('some login features')" > login.txt
git add login.txt && git commit -m 'Add login feature'
git push -u origin feature-login
git checkout main
git merge feature-login && git push
echo 'Here are some text Version 1' >> login.txt
git add login.txt && git commit -m 'Add Version 1'
git push
git checkout feature-login
echo 'Here are some text to cause a conflict Version 2' >> login.txt
git add login.txt && git commit -m 'Add Version 2'
git pull origin main --no-rebase
```

Edit `login.txt`, keep the intended lines, remove `<<<<<<<`, `=======`, and `>>>>>>>`, then:

```bash
git add login.txt
git commit -m 'Resolve conflict between main and feature-login'
git push
git log --oneline --graph --all
```

**Alternative.** Rebase can produce cleaner private-branch history but rewrites commits and distracts from merge conflict mechanics. A GitHub pull request is preferable for reviewed teamwork but the challenge first exposes raw Git operations.

## Challenge 2: Work with your assigned private repository

**Goal.** Accept the assigned private-repository invitation within seven days using the correct GitHub account, verify access without creating or renaming an organization repository, then connect the existing local repository to that pre-populated repository, fetch first, merge unrelated local/remote roots without destroying either, resolve conflicts, and push.

```bash
ssh -T git@github.com
git remote add origin git@github.com:rmit-vietnam-computing-technologies/<assigned-repo>.git
# If origin already exists instead:
git remote set-url origin git@github.com:rmit-vietnam-computing-technologies/<assigned-repo>.git
git fetch origin
git log --oneline --graph --decorate --all
git branch --set-upstream-to=origin/main main
git pull --no-rebase --allow-unrelated-histories --no-edit
```

Resolve any markers, `git add <file>`, commit the merge, then `git push origin main`. Do not rename the assigned repository or force-push over its README/history. `--allow-unrelated-histories` is normally needed only for this first merge.

**Alternative.** Cloning the assigned repository and copying local files is normally simpler, but avoids the intended independent-history lesson. Force-push would erase remote work and is inappropriate.

## Challenge 3: Collaborate with a partner using Git

**Goal.** Invite a collaborator, both clone and contribute name files on branches, deliberately edit the same line to create a conflict, merge to `main`, and have one partner raise a pull request that the other reviews/merges.

```bash
git clone git@github.com:<owner>/<repo>.git
cd <repo>
git checkout -b features/<your-name>
echo 'Hello! My name is <Your Name>!' > <your-name>.txt
git add .
git commit -m 'Add <Your Name> introduction'
git push -u origin features/<your-name>
```

Before more work, synchronize with `git fetch origin`, update `main`, then merge `main` into the feature branch. Resolve the shared-file conflict, push, open a PR, and let the other partner review/merge. Both finish with `git checkout main && git pull --no-rebase`.

Use descriptive `features/<name>`, `fix/<bug>`, or `hotfix/<bug>` branches. Verify with `git log --graph --decorate --oneline --all`.

**Alternative.** Direct pushes to `main` are faster for disposable repositories but remove review and controlled conflict handling. Forks are ideal when contributors lack direct write access, but add needless setup for invited partners.
