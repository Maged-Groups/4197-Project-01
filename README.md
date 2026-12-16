# Remote GIT Commands

## To link local repo to online repo
```bash
git remote add origin <REPO_URL>
```

## To Push your updates
1- Add changes to staging
```bash
git add .
```

2- Commit Staged Changes
```bash
git commit -m "MY MESSAGE"
```

3- Push the commits
```bash
# First time only
git push -u origin main

# Next pushes
git push
```
