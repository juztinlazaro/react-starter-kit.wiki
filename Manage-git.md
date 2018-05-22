

### Develop a new feature in 'master' branch
##### 1. Create a feature branch based off of master.
```bash
$ git checkout master
$ git checkout -b INITIALNAME-TICKETNUMBER `eg. JSL-GEN-143`
$ git push —set-upstream INITIALNAME-TICKETNUMBER
```
##### 2. Develop the code for the new feature and commit as you go.
```bash
// make changes
$ git add -A
$ git commit -m `"TICKET: JSL-GEN-143 && AFFECTED: PROFILE VIEWER && CHANGES: ENHANCE LOADING"`

// make more changes
$ git add -A ...to add all
$ git commit -m `"TICKET: JSL-GEN-143 && AFFECTED: PROFILE VIEWER && CHANGES: ENHANCE LOADING"`
```

##### 3. Push your branch to remote.
```bash
// make sure that you commit all changes before git pull
$ git pull origin master

// if you have conflict you need to resolved it first
$ git push --set-upstream origin JSL-GEN-143
```

## How to undo (almost) anything with Git
**[click here](https://github.com/blog/2019-how-to-undo-almost-anything-with-git)**