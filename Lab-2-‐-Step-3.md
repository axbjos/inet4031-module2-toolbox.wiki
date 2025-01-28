# Step 4 - Add Files to Your Repo

Empty repositories are no fun. so let's add some files.

## Copy Files Into Your Repository

We are going to use the command line to copy files into your newly cloned local repo directory.

Everything we are doing in this step is happening on YOUR LAPTOP.  Nothing is going on out on GitHub at this point.  We cloned the repo from GitHub and are now working on that **copy** on our laptops.

Open up a terminal/command-line prompt and use the "cd" command (cd = "change directory") to navigate to the repository directory you cloned in Step 2.

<img width="895" alt="Screenshot 2025-01-21 at 3 19 11 PM" src="https://github.com/user-attachments/assets/b4814e8f-ac20-4385-b669-8da82f750c13" />

Verify you are in the directory by running the "pwd" command (pwd = "show me my **present** working directory"):

```
pwd
```
<img width="902" alt="Screenshot 2025-01-21 at 3 20 50 PM" src="https://github.com/user-attachments/assets/b1c6c5d2-135e-4346-8351-ea4127c8f77a" />

Similar to the screenshots, you should now see that you are in the repo directory under your user's directory.

Now use the "dir" command (Windows) or "ls" command (Mac) to view the contents of the directory:

<img width="903" alt="Screenshot 2025-01-21 at 3 22 10 PM" src="https://github.com/user-attachments/assets/ecf78a48-f19c-4419-a2e2-7a1c6bdc2894" />

You should see exactly one file in the repository directory:  README.md

View the README file by using the "more" command:

```
more README.md
```

Hit Return (Mac) or Enter (Windows) to get the command line prompt back.

"more" is a command that let's you easily see what is inside a regular text file without the need to open it in an editor.  Like "show me more."

The content of the README.md file is in a format called "markdown".   Use the web or ai to learn about Markdown - we will be using it a lot this semester.

<img width="906" alt="Screenshot 2025-01-21 at 3 26 17 PM" src="https://github.com/user-attachments/assets/3f69f7e9-c906-49e8-92a6-fea8e9645e41" />

Now let's use the Copy command to copy a file into this directory.

Locate the directory of the instructor repository you cloned for Module 1 Lab 1 Step 4 here:  [Lab 1 Step 4](https://github.com/axbjos/inet4031-module1-introduction/wiki/Lab-1-%E2%80%90-Step-4#clone-the-module-1-repo)

In the instructor's example below notice that both directories are in \Users\jaxberg - my HOME directory.

<img width="901" alt="Screenshot 2025-01-21 at 3 35 13 PM" src="https://github.com/user-attachments/assets/2fd649ee-574d-4281-b1f0-d1aa081d5a0b" />

Now use either the dir (Windows) or ls (Mac) command to view the contents of the directories.

When using dir/ls by itself - it will show (as we've seen) the contents of the directory you are currently in - your present working directory.  If you put a directory name after dir/ls it will show the contents of THAT directory.

(Mac)
```
ls inet4031-module1-introduction
```

OR

(Windows)
```
dir inet4031-module1-introduction
```

You should see the contents of that directory:

Mac

<img width="902" alt="Screenshot 2025-01-21 at 3 50 29 PM" src="https://github.com/user-attachments/assets/93e0c523-098e-4121-ba15-1a9515ec96da" />

Windows

![Screenshot 2025-01-21 155259](https://github.com/user-attachments/assets/345922a6-fd92-40b1-8eca-5f407f750ac6)

Using your command line's "copy" command, copy these two files from the inet4031-module1-introduction directory to your inet4031-module2-lab2 directory.

* user-processing.py
* list-of-users.txt

Use Web Search or AI to research how to copy these two files from one directory to the other using the command line.  

** On the Mac you will use the "cp" command and on Windows you will use the "copy" command (you must use the command line and these commands). **

You must use the command line!  If I see or find out you used the GUI - zero points for this assignment.

After copying, the two files should be in the inet4031-module2-lab2 repo directory:

<img width="900" alt="Screenshot 2025-01-21 at 3 58 47 PM" src="https://github.com/user-attachments/assets/7276f98d-727a-490c-a8c1-58a54069e537" />

## LAB 2 - STEP 3 - SUBMISSION ITEM #3

Submit TWO screenshots to your Submission Document.

1. **Screenshot(s) of the copy command you used to copy the files showing that it worked**
2. Screenshot of the output of the ls/dir command showing the two files were copied to inet4031-module2-lab2


