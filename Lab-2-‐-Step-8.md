# Install the Jupyter Notebook System

In this Step we are going to install the Jupyter Notebook system.

## It's a all about the data...

Remember that our context for this activity is an IoT Application.  Data is collected, processed, and stored.  Once that data is no longer in motion we will need to analyze it.

The data-analysis people in our fictitious context need to analyze that IoT data.  Their preferred programming language is Python and they use a "Notebook" style of programming.

BUT...they don't really use Python to write programs - they use Python to solve problems and analyze data.  Many data analysts / data scientists prefer the "Notebook" style of code development.  This style of code development was made popular by commercially available packages such as Mathematica and MatLab.

The Jupyter Notebook system is a popular way to use Python for problem solving (data science, engineering, etc)

We will get as far as getting Jupyter installed in this lab and verifying it works. Still only the 2nd week of class...let's not get too carried away yet. We'll do more with Jupyter in upcoming labs.

[Jupyter Notebook](https://jupyter.org)

## Real World Example of Jupyter Notebook Use

An example is the UMN CFANS Research Platform called GEMS:

[CFANS GEMS](https://gems.umn.edu/services/gems-platform)

GEMS is used by data scientists to store, share, and analyze agriculture and food industry data - worldwide. Corporate sponsors and users of the GEMS platform include Cargill and PepsiCo.

The preferred style of code development for GEMS users is Jupyter Notebooks - both locally and hosted on servers/cloud.

## Learn about Jupyter Lab 

We are going to install the "Lab" version of project Jupyter on our laptops.

Jupyter is a browser-based application similar to Node-Red.  

In this Lab it will be installed by using the Python Interactive Package manager (PIP).  There are other ways to do it, but we're going to use PIP.

Before we get into PIP though - let's review what we did with the JavaScript derived NodeJS and Node-Red as some background...

## Review how NodeJS and Node-Red were installed on your laptop.

To install Node-Red we first had to install something so we could run JavaScript code on our laptops. Node-Red is written in JavaScript.  To facilitate this we installed "NodeJS" - a "runtime" for running JavaScript code.

We installed NodeJS by downloading an installer via the web via nodejs.org

After which...how was Node-Red installed?

It was installed via the command-line using this command (the command line is the ONLY way to install Node-Red):

```
npm install -g --unsafe-perm node-red
```

npm -> "Node Package Manager"

[Node Package Manager](https://www.npmjs.com/)

"npm" is a command-line tool for managing NodeJS modules, packages, and applications.  The command above went out to the web and automatically downloaded and installed the code necessary to run Node-Red on NodeJS.

We refer to a tool like "npm" as a "package manager."  Say it with me: "Package Manager"

Go to the "npm" web site by clicking on the link above.  Then search for the Node-Red package...

<img width="1315" alt="Screenshot 2025-01-28 at 10 14 07 AM" src="https://github.com/user-attachments/assets/5727a93d-d18c-4e3c-9479-1ccb2acd36b5" />

You should be able to see details about Node-Red:

<img width="1351" alt="Screenshot 2025-01-28 at 10 14 20 AM" src="https://github.com/user-attachments/assets/077b3221-e1f3-45bf-a09f-2bc5ce409785" />

Click on the Dependencies tab:

<img width="1333" alt="Screenshot 2025-01-28 at 10 22 17 AM" src="https://github.com/user-attachments/assets/7187f6a1-125e-4eac-a56b-0223e2f22a15" />

Looks like Node-Red has 13 "Dependencies." In other words Node-Red, as an application (and a browser-based one at that), has code that is "THE Node-Red" code, but then also relies on code from other packages.  For example (and this might not make sense right now but...) Node-Red relies on the "express" package.   

Click on "express"

<img width="1327" alt="Screenshot 2025-01-28 at 10 25 09 AM" src="https://github.com/user-attachments/assets/47890864-1589-4d08-bbb4-53f0d3b7139f" />

Looks like it is some sort of "web framework"....whatever that is (for now).

How many dependencies does Express have?  Looks like 31.  Click on that:

<img width="1330" alt="Screenshot 2025-01-28 at 10 26 35 AM" src="https://github.com/user-attachments/assets/c94e7e9b-4c86-4398-a219-d702dab4c41f" />

One could just keep clicking on the various package dependencies.  

What this tells you is that an application like Node-Red is not just this single entity or "thing." In other words, an app where a developer or team of developers wrote ALL the code to make Node-Red work.  That's not really how modern application development works.

Node-Red uses and leverages other packages, that rely on other packages, that rely on other packages...  Modern development is often more about plugging together existing code vs. writing new code.  Need your JavsScript code to send JSON data to another system using SSH?  Somebody probably already has a well-tested and complete package out there for that.  If we use that package, it is not a dependency that our application has.  System administrators are often involved in managing application dependencies.

Also remember that Node-Red is a "SERVER APP."  Yes we are running it on our laptops...but it could be deployed on a server in our datacenter or in the cloud as well (which we will eventually do).  

This is a very different world from installing an app on our smartphone here where we just tap-to-install... 

Regular people do that stuff. We are IT professionals.

**IT INFRASTRUCTURE!** 

We are not regular people...

The applications and packages that run on IT Infrastructure are complex and have lots of DEPENDENCIES.

A Package Manager like NPM makes sure that when we want to install an application like Node-Red, that the package is installed along with all of it required dependencies.

## Back to Python, Jupyter, and PIP

How we manage Jupyter is similar.  We use a Package Manager.

The Python PIP Package Manager does the same thing for the Python language:

[Package Installer for Python](https://pip.pypa.io/en/stable/)

When Python is installed on a machine, the PIP Package Manager is usually installed by default as well.

Make sure you have it installed by doing the following:

```
pip
```
On MacOS the convention is to use "python3" to run Python programs.  Python version 2 and Python version 3 are VERY different. Version 3 was a big overhaul of the language. So much so that some Python 3 code can't run on a Python 2 interpreter and vice versa. 

So there was a time when some systems, especially UNIX, had both Python 2 and 3 installed.

This was the case on the Mac up until a few releases ago (Macs includes Python 3 by default now)

Just like you need to run "python3" and not "python" to run a Python program on a Mac - it was once necessary to you use "pip3" to run the package manager. These days you only need to use "pip"

HOWEVER, on the Mac there are things that can mess this up. Especially if you somehow someway installed another different version of Python on your Mac (maybe you installed Homebrew for example).

**Consult your instructor if you see any weirdness here.**

**Windows Users**

You can also just type in:

```
pip
```

If PIP is working you should get some help-text back:

<img width="1171" alt="Screenshot 2025-01-28 at 10 47 50 AM" src="https://github.com/user-attachments/assets/d743f3be-b54b-4103-b547-01ae71f39eb4" />

Now let's go to the Jupyter website:  [Jupyter](https://jupyter.org)

Scroll down until you see "Jupyter Lab" (we're installing the much cooler "Lab" version).

Click on "Install JupyterLab"

Use the displayed command. Jupyter is a Python Package - and therefore we use PIP:

<img width="1326" alt="Screenshot 2025-01-28 at 10 51 02 AM" src="https://github.com/user-attachments/assets/53c11034-704e-4075-904e-9dd0ab54dadf" />

Give it a whirl:

<img width="1168" alt="Screenshot 2025-01-28 at 10 56 45 AM" src="https://github.com/user-attachments/assets/1eb32a8a-b2c2-4997-a433-c604cbd37603" />

The chances here are VERY HIGH that you might get an error message for some reason.  That's what working in IT is all about.

**MacOS Users:**

```
pip install jupyterlab
```

Should work...  If you encounter errors reach out to the instructor.


**Windows Users:**

You may get an error.  The errors usually contain a description about what to do.

Reach out to the instructor if you have any issues.


N**IMPORTANT** for this next step:  Make sure you are in your HOME DIRECTORY.

Open up a a new terminal to make sure you are in your home directory:

**MacOS**

Open up a terminal and type in "pwd"

<img width="1179" alt="Screenshot 2025-01-28 at 11 08 39 AM" src="https://github.com/user-attachments/assets/b1f36830-587d-4b20-a5ee-7d8cd43ebf3b" />


**Windows**

<img width="1175" alt="Screenshot 2025-01-28 at 11 08 51 AM" src="https://github.com/user-attachments/assets/3852b076-09d4-4c6c-8833-542c40c2904e" />

You should see what directory you're in.  Should be C:\Users\<yourusername> or /Users/<yourusername>

Now run Jupyter Lab:

```
jupyter lab
```

<img width="1172" alt="Screenshot 2025-01-28 at 11 01 03 AM" src="https://github.com/user-attachments/assets/79c801d0-f1db-4a3d-a920-4f0e1a8b0e67" />

A browser window should automatically open.  Remember that Jupyter, similar to Node-Red is a browser-based application.  It runs on our laptop, but we access it via the browser.

**Windows Users**, you might see this:

<img width="446" alt="Screenshot 2025-01-28 at 11 02 35 AM" src="https://github.com/user-attachments/assets/0d002bc6-edfe-48c7-a1ae-34648d0b0267" />

Select your preferred browser.

Hopefully everyone sees this:

<img width="1333" alt="Screenshot 2025-01-28 at 11 14 45 AM" src="https://github.com/user-attachments/assets/f0a4834d-d65c-47c4-8898-02c207b28717" />

Click on the repository/directory you created in earlier steps that have the Python, JavaScript, and Text file and open it.  Your inet4031-module2-lab2 directory/repo

<img width="1320" alt="Screenshot 2025-01-28 at 11 15 57 AM" src="https://github.com/user-attachments/assets/b6b8be79-54cc-4065-91e1-7ffb433a1f9b" />

Open up the Text file and User Processing Python Files:

<img width="1331" alt="Screenshot 2025-01-28 at 11 17 15 AM" src="https://github.com/user-attachments/assets/9fefcaf9-d749-43e7-9dba-41ad5bed97f9" />

## Create a Python Notebook

Let's create a "Notebook" version of our Python code.

Click File, then New, new Notebook:

<img width="655" alt="Screenshot 2025-01-28 at 11 17 52 AM" src="https://github.com/user-attachments/assets/2f40a582-2939-41af-aec4-09c109a98eb3" />

It might ask you to select a "Kernel" - go with whatever it defaults to.

<img width="1333" alt="Screenshot 2025-01-28 at 11 18 48 AM" src="https://github.com/user-attachments/assets/f48e522e-e3b6-432f-b44a-fc4860b4bfb9" />

Notice that the type of file created was an "ipynb" - Interactive Python Notebook

Rename the file to "user-processing.ipynb"

Copy the Python code from the .py file into the Notebook.  Get rid of the main function stuff.  And get rid of the try/catch block for right now.

<img width="1408" alt="Screenshot 2025-01-28 at 11 28 20 AM" src="https://github.com/user-attachments/assets/d3f3dcff-669b-443c-a514-529acba60c0c" />

Run it by clicking the "Run" icon:

<img width="1405" alt="Screenshot 2025-01-28 at 11 28 49 AM" src="https://github.com/user-attachments/assets/6f0eafd8-eed3-41bb-b648-6c184aeb7c2c" />

Since the code asks for user input - put in your response:

<img width="1431" alt="Screenshot 2025-01-28 at 11 29 32 AM" src="https://github.com/user-attachments/assets/517a00cf-32d2-4560-8598-c9053e258772" />

## LAB 2 - STEP 8 - SUBMISSION ITEM #10

Take a screenshot similar to the above and add it to your submission document.






