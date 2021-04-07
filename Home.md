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

- attempt to recover 2nd good commit
```
$ curl -u Kristian-Tan https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push/events
Enter host password for user 'Kristian-Tan':
[
  {
    "id": "15843469917",
    "type": "GollumEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "pages": [
        {
          "page_name": "Home",
          "title": "Home",
          "summary": null,
          "action": "edited",
          "sha": "7b7c0e0d954d9763c71e1dd4deacad5a9f7293c9",
          "html_url": "https://github.com/Kristian-Tan/coba-recover-forced-push/wiki/Home"
        }
      ]
    },
    "public": true,
    "created_at": "2021-04-07T08:35:32Z"
  },
  {
    "id": "15843462908",
    "type": "PushEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "push_id": 6863056879,
      "size": 1,
      "distinct_size": 1,
      "ref": "refs/heads/master",
      "head": "726b9ca742619c59ed7efa7f3ae0d1fc9a5aaf13",
      "before": "52710b6e7c0383382444ec0d2242b26be38adb58",
      "commits": [
        {
          "sha": "726b9ca742619c59ed7efa7f3ae0d1fc9a5aaf13",
          "author": {
            "email": "kristiantanuwijaya@staff.ubaya.ac.id",
            "name": "Kristian"
          },
          "message": "commit_3",
          "distinct": true,
          "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push/commits/726b9ca742619c59ed7efa7f3ae0d1fc9a5aaf13"
        }
      ]
    },
    "public": true,
    "created_at": "2021-04-07T08:35:03Z"
  },
  {
    "id": "15843442050",
    "type": "GollumEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "pages": [
        {
          "page_name": "Home",
          "title": "Home",
          "summary": null,
          "action": "edited",
          "sha": "ae82df1e2efd947d5e9257f8f5a49c3cc61443de",
          "html_url": "https://github.com/Kristian-Tan/coba-recover-forced-push/wiki/Home"
        }
      ]
    },
    "public": true,
    "created_at": "2021-04-07T08:33:32Z"
  },
  {
    "id": "15843439721",
    "type": "PushEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "push_id": 6863045743,
      "size": 1,
      "distinct_size": 1,
      "ref": "refs/heads/master",
      "head": "52710b6e7c0383382444ec0d2242b26be38adb58",
      "before": "4a3f751423e750326c463ac400812a4f51f768a8",
      "commits": [
        {
          "sha": "52710b6e7c0383382444ec0d2242b26be38adb58",
          "author": {
            "email": "kristiantanuwijaya@staff.ubaya.ac.id",
            "name": "Kristian"
          },
          "message": "commit_2_bad",
          "distinct": true,
          "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push/commits/52710b6e7c0383382444ec0d2242b26be38adb58"
        }
      ]
    },
    "public": true,
    "created_at": "2021-04-07T08:33:22Z"
  },
  {
    "id": "15843418773",
    "type": "PushEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "push_id": 6863035508,
      "size": 1,
      "distinct_size": 1,
      "ref": "refs/heads/master",
      "head": "4a3f751423e750326c463ac400812a4f51f768a8",
      "before": "87aafec7ddcb261425cfe00ce74ba3b7d51c66f4",
      "commits": [
        {
          "sha": "4a3f751423e750326c463ac400812a4f51f768a8",
          "author": {
            "email": "kristiantanuwijaya@staff.ubaya.ac.id",
            "name": "Kristian"
          },
          "message": "commit_2_good",
          "distinct": true,
          "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push/commits/4a3f751423e750326c463ac400812a4f51f768a8"
        }
      ]
    },
    "public": true,
    "created_at": "2021-04-07T08:31:52Z"
  },
  {
    "id": "15843394061",
    "type": "GollumEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "pages": [
        {
          "page_name": "Home",
          "title": "Home",
          "summary": null,
          "action": "edited",
          "sha": "6eb6ae58e3e71da932b3a89f58e8a4f68c81cb0b",
          "html_url": "https://github.com/Kristian-Tan/coba-recover-forced-push/wiki/Home"
        }
      ]
    },
    "public": true,
    "created_at": "2021-04-07T08:30:09Z"
  },
  {
    "id": "15843386894",
    "type": "PushEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "push_id": 6863020078,
      "size": 1,
      "distinct_size": 1,
      "ref": "refs/heads/master",
      "head": "87aafec7ddcb261425cfe00ce74ba3b7d51c66f4",
      "before": "15927842cac8305bebbf810d83c42f7574c17537",
      "commits": [
        {
          "sha": "87aafec7ddcb261425cfe00ce74ba3b7d51c66f4",
          "author": {
            "email": "kristiantanuwijaya@staff.ubaya.ac.id",
            "name": "Kristian"
          },
          "message": "commit_1",
          "distinct": true,
          "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push/commits/87aafec7ddcb261425cfe00ce74ba3b7d51c66f4"
        }
      ]
    },
    "public": true,
    "created_at": "2021-04-07T08:29:39Z"
  },
  {
    "id": "15843359934",
    "type": "GollumEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "pages": [
        {
          "page_name": "Home",
          "title": "Home",
          "summary": null,
          "action": "created",
          "sha": "ad832555ceaec9b467c52f7c4e639f0675012eb8",
          "html_url": "https://github.com/Kristian-Tan/coba-recover-forced-push/wiki/Home"
        }
      ]
    },
    "public": true,
    "created_at": "2021-04-07T08:27:46Z"
  },
  {
    "id": "15843330684",
    "type": "CreateEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "ref": "master",
      "ref_type": "branch",
      "master_branch": "master",
      "description": null,
      "pusher_type": "user"
    },
    "public": true,
    "created_at": "2021-04-07T08:25:45Z"
  },
  {
    "id": "15843215446",
    "type": "CreateEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "ref": null,
      "ref_type": "repository",
      "master_branch": "master",
      "description": null,
      "pusher_type": "user"
    },
    "public": true,
    "created_at": "2021-04-07T08:17:44Z"
  }
]
```

- event-of-interest found:
```

  {
    "id": "15843418773",
    "type": "PushEvent",
    "actor": {
      "id": 18624029,
      "login": "Kristian-Tan",
      "display_login": "Kristian-Tan",
      "gravatar_id": "",
      "url": "https://api.github.com/users/Kristian-Tan",
      "avatar_url": "https://avatars.githubusercontent.com/u/18624029?"
    },
    "repo": {
      "id": 355466035,
      "name": "Kristian-Tan/coba-recover-forced-push",
      "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push"
    },
    "payload": {
      "push_id": 6863035508,
      "size": 1,
      "distinct_size": 1,
      "ref": "refs/heads/master",
      "head": "4a3f751423e750326c463ac400812a4f51f768a8",
      "before": "87aafec7ddcb261425cfe00ce74ba3b7d51c66f4",
      "commits": [
        {
          "sha": "4a3f751423e750326c463ac400812a4f51f768a8",
          "author": {
            "email": "kristiantanuwijaya@staff.ubaya.ac.id",
            "name": "Kristian"
          },
          "message": "commit_2_good",
          "distinct": true,
          "url": "https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push/commits/4a3f751423e750326c463ac400812a4f51f768a8"
        }
      ]
    },
    "public": true,
    "created_at": "2021-04-07T08:31:52Z"
  },
```
- we got that commit_2_good have hash of ```4a3f751423e750326c463ac400812a4f51f768a8```
- attempt to create a new branch that points to that hash
```
$ curl -u Kristian-Tan -X POST -d '{"ref":"refs/heads/branch-recover-commit_2_good", "sha":"4a3f751423e750326c463ac400812a4f51f768a8"}' https://api.github.com/repos/Kristian-Tan/coba-recover-forced-push/git/refs
```