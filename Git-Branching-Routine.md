Summary of routine: do local work, commit and push to branch, PR my own thing in the GitHub website browser, merge my work to master if no issue, come back to my terminal, pull master and rebase my branch off of master if I merged.

Set up your own branch for contribution:

You are now on your local branch. Your local branch will not appear at the remote (in github browser) until you make a push.
```
git checkout -b branch_name
```

Lists all your local branches.
```
git branch -a
```

Delete a branch.
```
git branch -d branch_name
```

## Small routine (numbered steps in terminal):
1. git status to check which branch I am on
2. git checkout branch_name to switch branches (if you have finder open, the image may change)
... do some work on my local branch

3. git add specific_folder/specific_file I changed (I tend to not use git add . when collaborating on repos, only specific things I know I want to stage to be merged in master - reduces potential for conflict at every step)

4. git commit -m "blah blah"

5. git push origin branch_name (have to specify the branch you are on, to push to remote)

    ... go to the github browser to make PR (usually shows as a green bar at the top if it detects your recent commits, if it doesn't then use the dropdown to select the branch you just pushed to to compare with master)

    ... review if there are conflicts

    ... if there are conflicts resolve them in the browser because it's easier to see there than deal with in the terminal

    ... merge with master

6. git checkout master (it's origin/master on mac but I think on linux it's just master...anyway the point is switch from the branch you just pushed from to master)

7. git pull

   git checkout branch_name

   git rebase master

   ... do work, rinse and repeat at first step when I'm ready to push something.
