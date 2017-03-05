Lees ook https://stride-apollo.github.io/post/git/

Creatie:
```
git checkout -b newBranch
git push -u both newBranch
```

Aanpassingen:
```
git add / git commit / ...
```

Om de *master* in *newBranch* te mergen (bijvoorbeeld wegens nieuwe functionaliteit in master):
```
git fetch          # <--- als ge nog niet de nieuwe aanpassingen hebt
git merge master
```

Klaar? PR in github, mergen in github. Opkuis:
```
git checkout master
git branch -d newBranch     # lokaal deleten
git push both :newBranch    # remote deleten
```