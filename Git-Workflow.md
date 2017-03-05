Lees ook https://stride-apollo.github.io/post/git/

Creatie:
```sh
git checkout -b newBranch
git push -u both newBranch
```

Aanpassingen:
```sh
git add / git commit / ...
```

Om de **master** in **newBranch** te mergen (bijvoorbeeld wegens nieuwe functionaliteit in master):
```sh
git fetch                   # als ge nog niet de nieuwe aanpassingen hebt
git merge master
```

Klaar? PR in github, mergen in github. Opkuis:
```sh
git checkout master
git branch -d newBranch     # lokaal deleten
git push both :newBranch    # remote deleten
```