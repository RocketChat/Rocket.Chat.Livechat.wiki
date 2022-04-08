## Steps
1. Go to `develop` branch

```
git checkout develop
```

2. Update `develop` branch with Github latest version

```
git pull [remote] develop
```

3. Create a new branch with the release name/version

```
git checkout -b release-x.x.x
```

4. Change package.json version, update the CHANGELOG.md file

5. Add the files changed, commit, push

```
git add .
git commit -m"Release x.x.x"
git push [remote] [release-x.x.x]
```

6. Open a pr using master as base
    - Title: Release x.x.x
    - Description: New things from CHANGELOG.md

7. When ready to merge, don't forget to **NOT USE** squash merge

8. Update `develop` with latest version of `master`