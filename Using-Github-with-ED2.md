

1 - Get the latest code from the main repository
```bash 
git pull upstream master
```

2 - Do some coding

3 - Commit after each chunk of code (multiple times a day)
```bash
git commit -m "<some descriptive information about what was done>"
```

4 - Push to YOUR Github (when a feature is working, a set of bugs are fixed, or you need to share progress with others)
```bash
git push origin <branchname>
```

5 - Before submitting code back to the main repository, make sure that code compiles
```bash
./scripts/build.sh -c
```

6 - submit pull request ([see github documentation](https://help.github.com/articles/using-pull-requests))
