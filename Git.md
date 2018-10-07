* CheatSheet: https://services.github.com/on-demand/downloads/github-git-cheat-sheet/
* Configuring a remote for a fork (define upstream): https://help.github.com/articles/configuring-a-remote-for-a-fork/
* Syncing a fork: https://help.github.com/articles/syncing-a-fork/
* **Gitignore Visual Studio:** https://github.com/github/gitignore/blob/master/VisualStudio.gitignore

```
$ git status
$ git add [file]
$ git commit -m"[descriptive message]"
$ git fetch [remote]
$ git pull
$ git push [remote] [branch]
```

**Switch origin (push an already version controlled repo to another origin)**

```
git remote rename origin old-origin
git remote add origin http://newtarget.git
git push -u origin --all
git push -u origin --tags
```

**Git global setup**

```
git config --global user.name "Hans Müller"
git config --global user.email "hans.mueller@test.com"
```

**Create a new repository**

```
git clone http://gitserver/Iot.Lua.git
cd Iot.Lua
touch README.md
git add README.md
git commit -m "add README"
git push -u origin master
```

**Existing folder**

```
cd existing_folder
git init
git remote add origin http://gitserver/Iot.Lua.git
git add .
git commit -m "Initial commit"
git push -u origin master
```

**Existing Git repository**

```
cd existing_repo
git remote rename origin old-origin
git remote add origin http://gitserver/Iot.Lua.git
git push -u origin --all
git push -u origin --tags
```

**Ungit**

just do `rm -r .git`
