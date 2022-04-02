```console
git checkout develop
git checkout -b release-x.x.x
// change package.json version, update changelogs
git add .
git commit -m"Release x.x.x"
git push
// open a pr using master as base
```