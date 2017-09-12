## Guide to deployment on heroku

### Requirements:

* Heroku-cli

if you are using ssh options for git, you will need to upload your public ssh key to your heroku account
```git
git pull origin master
__Switch to temporary live branch for upload, if no local live branch is present, the option -b is needed__
git checkout live
git merge <branch to merge from> // Merge the bug fix to the live branch we switched to
grunt build 
git add -A
git commit -m 'public dist'
git push heroku -f live:master //Push live branch to heroku master branch
git checkout master // jump back to development branch
```

If this is the first time you are pushing to heroku you may need to add heroku to as a remote location:

Check which remote locations are available:

``` git
git remote -v
git remote add heroku git@heroku.com:<projectname>.git
```

In this case the project name is arkadrecruitment.

