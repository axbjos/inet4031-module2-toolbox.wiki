# Install NodeJS on Your Laptop

NodeJS is an interpreter (runtime) that can run JavaScript Code on a computer.

JavaScript was originally designed to run inside a web browser - providing client-side interactivity to web pages.

Now JavaScript is also used as a general purpose language.  To run JavaScript on a computer - we need NodeJS.

Why are we installing NodeJS?

* Practice installing a programming language "runtime" on a system. You've probably worked with C, Java, and/or Python before - so let's do JavaScript. Another programming language!
* Gain exposure to the **most popular programming language in the world*** on the Web/Internet: JavaScript.
* Might not make sense now, but it is a sneak peak at the building blocks of a "server application."
* Need NodeJS to run a tool called "Node Red" - this we are going to use for the hypothetical "IoT Application"

## Let's Install NodeJS

Open a new browser window or tab and go to the following website:

[NodeJS Website](https://www.nodejs.org)

Click on the Download button which should automatically download the installer appropriate for your system Mac or Windows.

<img width="1603" alt="Screenshot 2025-01-27 at 7 50 38 PM" src="https://github.com/user-attachments/assets/2d775f01-384c-49be-9ffc-bdb9a89286c5" />

Run the installer.  Mac and Windows installers are similar.

<img width="692" alt="Screenshot 2025-01-27 at 7 51 13 PM" src="https://github.com/user-attachments/assets/cfbc5ca0-6e11-41b2-a6c2-50f3248beb64" />

**WINDOWS USERS ONLY**

You will be asked a question about if you want to install a package manager named "Chocolatey."  You do NOT.  Don't check the box.

<img width="564" alt="Screenshot 2025-01-27 at 7 51 46 PM" src="https://github.com/user-attachments/assets/a29f99c7-97ec-4394-b463-4ef1b979695d" />

Once NodeJS is installed, open up a new terminal prompt.  Anytime a new language/command interpreter is installed, one must quit any open terminal sessions and open up new ones for the change to take effect.

NodeJS works similarly to the Python Interpreter.  If you just type in "node" on the command line, you are put into the interactive interpreter.

Type in:

```
console.log("Hello World!")
```

Ta-Da! You can now write JavaScript programs on your computer as well!

<img width="1178" alt="Screenshot 2025-01-27 at 7 56 27 PM" src="https://github.com/user-attachments/assets/a7f31b35-c2c9-4fdf-ad69-263855c96f1b" />

Now use the command line to navigate to the directory that you clone in Module 1 Lab 1.

Like this:

<img width="1182" alt="Screenshot 2025-01-27 at 8 01 06 PM" src="https://github.com/user-attachments/assets/15e85905-54e2-4be2-996b-ebda14df8547" />

Inside you should see the JavaScript version of the "user-processing" file.

Go ahead and run it like this:

```
node user-processing.js
```

The code should run.

<img width="1182" alt="Screenshot 2025-01-27 at 8 02 57 PM" src="https://github.com/user-attachments/assets/5aa076db-b3ea-4bf3-b933-a0680544743e" />

Take some time to compare the JavaScript code and the Python code and notice how different they are.  JavaScript syntax is modeled after C++/Java syntax. 

Remember though that JavaScript and Java have NOTHING IN COMMON other than the letters J-A-V-A.  They are completely different languages, created by different groups, at different points in history.  There is no common link between them.

Using prior steps as a guide, copy the user-processing.js file from the Module 1 directory to the new inet4031-module2-lab2 repository directory you created in prior steps.

Look at what I did below to copy the user-processing.js file from the Module 1 repo/directory to the Module 2 one create for this assignment.  Can you follow along with what I did?  Look at the commands I ran.

<img width="1180" alt="Screenshot 2025-01-27 at 8 07 20 PM" src="https://github.com/user-attachments/assets/91fd74d2-8cea-4904-9bc7-46ec9f691ee5" />

## LAB 2 - STEP 6 - SUBMISSION ITEM #6

Explain what each of the commands did above and why they successfully copied the user-processing.js file from one directory to the other.

Now run a git status

```
git status
```

You should see this:

```
jaxberg@Joes-MacBook-Pro inet4031-module2-lab2 % git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	user-processing.js

nothing added to commit but untracked files present (use "git add" to track)
jaxberg@Joes-MacBook-Pro inet4031-module2-lab2 % 
```

Use directions from prior steps to commit this file to the repository and publish to your remote repo on GitHub.

## LAB 2 - STEP 6 - SUBMISSION ITEM #7

Take a screenshot similar to what you see below, showing that the file was successfully published to your remote repo on GitHub.

<img width="1747" alt="Screenshot 2025-01-27 at 8 11 56 PM" src="https://github.com/user-attachments/assets/950a8b23-6bed-4c34-a061-fad775b14438" />









