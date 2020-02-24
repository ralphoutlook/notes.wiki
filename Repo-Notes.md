# Repo Notes
## fetch repo
This will fetch the latest repo, sometimes it will have some environment compatible problem. 
```
$ mkdir -p bin
$ curl -s http://commondatastorage.googleapis.com/git-repo-downloads/repo -o bin/repo
```
or 
```
$ git clone --branch v1.13.9.4 --depth=1 https://gerrit.googlesource.com/git-repo bin
$ rm -rf bin/.git
```
***
## manifest
- [manifest notes](https://github.com/ralphoutlook/notes/wiki/manifest)
***
## fetch manifest and sync source code
```
$ repo init -u $url -b $branch -m $manifest
```
then you will get ${manifest}.xml, after having manifest file, use `repo sync` to synchronize
the source code. 
```
$ repo sync
```
***