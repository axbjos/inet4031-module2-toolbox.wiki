# Step 4 - Track and Commit the Files to the Respository

We've copied some files to our Module 2 repo - now let's have Git track them.

## Have Git Track the Changes

In Step 3 we added two files to your repository:  The user-processing.py file and the list-of-users.txt file.

Even though it seems like the inet4031-module2-lab2 directory is just a directory - remember it was created by Git - so it has "special powers" of a sort.

Navigate the inet4031-module2-lab2 directory/repo.  Use the "cd" command to "change directory."  Then use either dir (Win) or ls (Mac) to list the files.

<img width="903" alt="Screenshot 2025-01-21 at 4 05 12 PM" src="https://github.com/user-attachments/assets/b9b80cd7-9c22-47a6-8b70-7e9f228f6704" />

Now let's run a couple of Git commands...

First run this one:

```
git status
```

You should see something like this:

<img width="899" alt="Screenshot 2025-01-21 at 4 06 18 PM" src="https://github.com/user-attachments/assets/a7bb7f3c-4448-4107-9e21-560a9bb774e1" />

Since this directory is actually a Git Repository - Git (on your laptop) is tracking changes made to it.  That is the core functionality of a document repository tool like Git.

Notice that Git is aware that two files have been copied into the repository - but they are not being tracked.  So let's track them:

```
git add .
```

Make sure you type in **"git add ."**  The "." or DOT is important.  That is Git's "wildcard character."  

We could've run git add two times - one for each file like this:

```
git add user-processing.y
git add list-of-users.txt
```

BUT "git add ." will add all untracked changes with one command.

After typing in "git add ." you won't see anything happen.  So run a "git status" to see what did happen:

```
git status
```

This should show that the files are now "tracked."  But we are not done yet!  The files were added to the repo, but now these changes need to be "committed."

<img width="902" alt="Screenshot 2025-01-21 at 4 10 16 PM" src="https://github.com/user-attachments/assets/73f17107-c660-44ec-93af-ffb273de6534" />

So what Git is saying here is that while changes to these files are being "tracked" - the changes to the repository are not yet "committed."  For a change to be permanent from Git's perspective these changes need to be committed. 

```
git commit -m "first commit"
```

The commit command has a "switch", the "-m" (dash m).  The -m indicates the message to use for the commit.  In other words...Git wants to also add and track information about why this commit is being made. If this is the first time adding files to a repository, I usually just say "first commit."

After typing in this command you may get an error message saying the the User and Email is not set like this:

<img width="806" alt="Screenshot 2025-01-28 at 2 15 37 PM" src="https://github.com/user-attachments/assets/33196cfe-33e8-4265-bdad-3eec9553f27e" />

All Git is saying here is that it also wants to know "who" is making the commit. It will show you what commands to run.  Do what the message says and run the two commands.  Here is how the instructor did it:

<img width="958" alt="Screenshot 2025-01-28 at 2 16 39 PM" src="https://github.com/user-attachments/assets/ce288563-6812-4d2e-9637-fd16e73e4d68" />

Now attempt the commit again (re-run the git commit command above) and you should see this:

<img width="893" alt="Screenshot 2025-01-21 at 4 16 53 PM" src="https://github.com/user-attachments/assets/bd72ae11-51e7-4d7f-9b3a-9c688d715794" />

Run the git status command again:

```
git status
```

And you should see something like this:

<img width="907" alt="Screenshot 2025-01-21 at 4 18 27 PM" src="https://github.com/user-attachments/assets/cb3ff1f3-f908-4cfe-8e13-91a1fb1bb63f" />

So now all of our current changes to the local repository have been added/tracked and committed to the repo.

BUT notice what the message says:

```
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)
```

Git is now saying that our local branch of code is "ahead" of "origin/main" by 1 commit.

**What does that mean?**

The "origin" in this case is the repository out on GitHub.  The repo we originally cloned.  Our "LOCAL" clone of the repo now has changes that the "REMOTE" repo on GitHub does not have.

Once again run the git status command:

```
git status
```

And then do a listing of the directory: ls (Mac) or dir (Windows)

```
ls
```

<img width="1182" alt="Screenshot 2025-01-27 at 6 51 24 PM" src="https://github.com/user-attachments/assets/7d030bd2-6a1a-4095-bf17-82155d5067f7" />

Now open a web browser and view the repository online (make sure to refresh the page):


<img width="1755" alt="Screenshot 2025-01-27 at 6 53 35 PM" src="https://github.com/user-attachments/assets/f4f04ba1-6b84-416f-b992-0a0ce65b5b8c" />

So indeed our local repo has files being tracked that the remote repository does not.  We'll tackle that in Step 5.  For now do the following:

## LAB 2 - STEP 4 - SUBMISSION ITEM #4

Add screenshots similar to the two above show that the LOCAL repo has files tracked that the REMOTE repo on GitHub does not.



