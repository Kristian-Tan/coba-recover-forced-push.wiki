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
