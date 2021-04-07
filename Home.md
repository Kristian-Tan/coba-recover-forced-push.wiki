Steps:

- create new repository in github called Kristian-Tan/coba-recover-forced-push
- create new file README.md through github's web interface and commit it as 'initial_commit'
- open terminal
```
$ cd /tmp
$ git clone git@github.com:Kristian-Tan/coba-recover-forced-push.git

Cloning into 'coba-recover-forced-push'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.

$ cd /tmp/coba-recover-forced-push
```
- make first commit
```
$ touch commit_1
$ git add .
$ git commit -m 'commit_1'

[master 87aafec] commit_1
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 commit_1

$ git push origin master

Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 281 bytes | 281.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To github.com:Kristian-Tan/coba-recover-forced-push.git
   1592784..87aafec  master -> master
```

- make second commit (good)
```
$ touch commit_2_good
$ git add .
$ git commit -m 'commit_2_good'

[master 4a3f751] commit_2_good
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 commit_2_good

$ git push origin master

Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 287 bytes | 287.00 KiB/s, done.
Total 2 (delta 0), reused 0 (delta 0), pack-reused 0
To github.com:Kristian-Tan/coba-recover-forced-push.git
   87aafec..4a3f751  master -> master
```
- make second commit (bad)
```
$ rm commit_2_good 
$ touch commit_2_bad
$ git add .
$ git commit --amend -m 'commit_2_bad'

[master 52710b6] commit_2_bad
 Date: Wed Apr 7 15:31:38 2021 +0700
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 commit_2_bad

$ git push --force origin master

Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 287 bytes | 287.00 KiB/s, done.
Total 2 (delta 0), reused 0 (delta 0), pack-reused 0
To github.com:Kristian-Tan/coba-recover-forced-push.git
 + 4a3f751...52710b6 master -> master (forced update)
```
- make third commit
```
$ touch commit_3
$ git add .
$ git commit -m 'commit_3'

[master 726b9ca] commit_3
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 commit_3

$ git push origin master

Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 254 bytes | 254.00 KiB/s, done.
Total 2 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To github.com:Kristian-Tan/coba-recover-forced-push.git
   52710b6..726b9ca  master -> master
```
