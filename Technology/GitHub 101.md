## You add a feature, and another colleague needs it in their branch

1. If uncommitted changes:
```
git stash
```
2. Switch to main and ensure their branch is up to date with `main`:
```
git checkout main
git pull origin main
```
3. Switch back to their branch:
```
git checkout their-branch
```
4. If uncommitted changes were stashed:
```
git stash pop
```
5. Merge your branch into theirs:
```
git merge your-branch
```
6. Resolve conflicts
7. Push their branch:
```
git push origin their-branch
```

## Your colleague merges with `main` and you want your changes on top of `main`

1. Ensure your branch is up to date with `main`:
```
git checkout main
git pull origin main
```
2. Rebase your branch on top of `main`:
```
git checkout your-branch
git rebase main
```
3. If conflicts during rebase, resolve and then:
```
git add .
git rebase --continue
```
4. Push on your branch:
```
git push --force-with-lease origin your-branch
```