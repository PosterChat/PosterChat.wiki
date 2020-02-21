## Releasing

To release a new version of the app:
1. Make you add the Heroku remote url
```
➜ git remote add heroku https://git.heroku.com/poster-chat.git
```
2. Make sure new changes haven't come in
```
➜ git pull                                                    
Already up to date.
```

3. Push to the Heroku remote
```
PosterChat on  master via 🐍 3.7.6 
➜ git push heroku master
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 4 threads
Compressing objects: 100% (7/7), done.
Writing objects: 100% (7/7), 1.19 KiB | 1.19 MiB/s, done.
Total 7 (delta 3), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:

...

remote: -----> Launching...
remote:  !     Release command declared: this new release will not be available until the command succeeds.
remote:        Released v11
remote:        https://poster-chat.herokuapp.com/ deployed to Heroku
remote: 
remote: Verifying deploy... done.
remote: Running release command...
remote: 
remote: Operations to perform:
remote:   Apply all migrations: admin, auth, contenttypes, poster, sessions
remote: Running migrations:
remote:   No migrations to apply.
remote: Waiting for release.... done.
To https://git.heroku.com/poster-chat.git
   52026e1..e232956  master -> master

```
In the above output, you will see that "Release commands" have been detected and are being applied. This can include things such as database migrations. 

## Rollback
To rollback to a specific version:
1. First list the releases 
```
➜ heroku releases
=== poster-chat Releases - Current: v11
v11  Deploy e2329560                                                             posterchat@gmail.com  2020/02/21 07:05:07 -0500 (~ 5m ago)
v10  Deploy 52026e1f                                                             posterchat@gmail.com  2020/02/21 06:41:53 -0500 (~ 29m ago)
v9   Deploy e062f0e8                                                             posterchat@gmail.com  2020/02/21 04:08:18 -0500 (~ 3h ago)
v8   Deploy fb1f3a36                                                             posterchat@gmail.com  2020/02/21 01:20:19 -0500 (~ 5h ago)
v7   Deploy 35f58dbe                                                             posterchat@gmail.com  2020/02/21 00:35:52 -0500 (~ 6h ago)
v6   Deploy a92a2f71                                                             posterchat@gmail.com  2020/02/20 21:55:08 -0500 (~ 9h ago)
v5   Deploy 5f6e9e01                                                             posterchat@gmail.com  2020/02/20 21:44:51 -0500 (~ 9h ago)
v4   @ref:postgresql-metric-18113 completed provisioning, setting DATABASE_URL.  posterchat@gmail.com  2020/02/20 21:44:50 -0500 (~ 9h ago)
v3   Attach DATABASE (@ref:postgresql-metric-18113)                              posterchat@gmail.com  2020/02/20 21:44:50 -0500 (~ 9h ago)
v2   Enable Logplex                                                              posterchat@gmail.com  2020/02/20 08:28:33 -0500 (~ 22h ago)
v1   Initial release        
```

Then rollback to the desired release
```
PosterChat on  master via 🐍 3.7.6 
➜ heroku releases:rollback v10 
Rolling back ⬢ poster-chat to v10... done, v12
 ▸    Rollback affects code and config vars; it doesn't add or remove addons.
 ▸    To undo, run: heroku rollback v11
``

