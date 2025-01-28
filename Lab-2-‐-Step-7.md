# Install Node-Red

Let's install a popular tool called "Node-Red."  It is a "low-code programming tool", based on NodeJS (hence written in JavaScript), that is often used as the basis for implementing event-driven applications such as the IoT

[Event-Driven Application Architecture](https://aws.amazon.com/event-driven-architecture/)

The "context" here is:

* Although it has many uses, in this context Node-Red is used to implement an Internet of Things (IoT) application.
* Node-Red is a tool used by our application developers/administrators to implement/test event-driven applications.
* Node-Red must be deployed to a dev/admin's desktop and as sys admins we should have experience with it too.
* Eventually this IoT Application will need to be deployed to a server or the cloud (future lab)

## Install Node-Red

Go to the Node-Red website and click on "documentation."

<img width="1335" alt="Screenshot 2025-01-27 at 8 19 16 PM" src="https://github.com/user-attachments/assets/91e41692-7fc1-4ffd-a197-70fdb82ab063" />

Click on "Getting Started"

<img width="1325" alt="Screenshot 2025-01-27 at 8 19 43 PM" src="https://github.com/user-attachments/assets/8da1e10c-a30e-4836-8561-4257c3d22872" />

Click on "Running Locally"

<img width="1231" alt="Screenshot 2025-01-27 at 8 20 04 PM" src="https://github.com/user-attachments/assets/bd9446b8-45e8-4a7d-aaae-dea04bb6b08b" />

Copy this command and run it:

<img width="1281" alt="Screenshot 2025-01-27 at 8 20 52 PM" src="https://github.com/user-attachments/assets/28a53e4b-e5f0-47c3-9892-3aee6af8e214" />


MAC USERS: The command should run as-is just fine.


WINDOWS USERS:  You will get errors.


First, "sudo" is a UNIX system only thing for running commands as "root."

Second, if you were using **Powershell**, it won't let you run the command. 

<img width="1173" alt="Screenshot 2025-01-27 at 8 24 09 PM" src="https://github.com/user-attachments/assets/f27238dd-0ac6-4bf8-bb9b-65dba1aa7580" />

WINDOWS USERS:

Open up a "Command Line Prompt" tab instead.

<img width="1168" alt="Screenshot 2025-01-27 at 8 25 00 PM" src="https://github.com/user-attachments/assets/fefb954f-c1c2-4750-8138-30a5936ed90c" />

Then run the command to install Node Red.  It should work.  If not - reach out to the instructor.

<img width="1171" alt="Screenshot 2025-01-27 at 8 26 00 PM" src="https://github.com/user-attachments/assets/cb58fe96-fa1e-413d-ad32-602b1ae182a5" />

**ALL USERS:**

Launch the Node-Red application by typing in:

```
node-red
```

WINDOWS USERS:

You will get a pop-up above allowing NodeJS through the firewall:

<img width="1327" alt="Screenshot 2025-01-27 at 8 27 40 PM" src="https://github.com/user-attachments/assets/b2b47b7c-48e9-43ce-ac13-732ce5bd2690" />

Click "Allow"

**CYBER SECURITY FOLKS: Why do you think it is asking for this?  What's going on?**

Node Red should now be running:

<img width="1171" alt="Screenshot 2025-01-27 at 8 29 41 PM" src="https://github.com/user-attachments/assets/d8b19236-eda3-4379-86a8-6e1d8f343839" />

**So what do you do now?**

Node Red is a WEB APPLICATION.

Open up a browser and navigate to http://localhost:1880

You should see the Node Red UI:

<img width="1329" alt="Screenshot 2025-01-27 at 8 30 54 PM" src="https://github.com/user-attachments/assets/f7db4ff8-4ea9-48a3-a5b4-9bdbf3b3a35c" />

Click through the dialog boxes and accept the defaults.

**"What am I looking at?"**

Node Red is a Low-Code programming tool used for developing and testing "Event Driven" applications.  Many applications in the Enterprise are event driven. Events happen and the application has to respond to them.

The Internet of Things is a good example of an event drive application.

Sensors periodically send readings (temp, humidity, etc) and an application must respond and process the information.

* Events are generated
* Data is processed
* Data is stored
* Data is analyzed
* Action is taken

We're not going to get that far though, for right now let's just make sure Node-Red is running...and maybe try to understand what Node-Red is.

**BASIC NODE-RED USE & OPERATION**

A Node-Red "program" (referred to as a "flow") is written by dragging pre-defined code blocks from the pallet on the left, placing them on the canvas, and then "connecting" them together.

Create a "flow" like this one. Just drag an "inject node" and a "debug node" out to the palette and connect them together.

<img width="1335" alt="Screenshot 2025-01-27 at 8 36 27 PM" src="https://github.com/user-attachments/assets/5654fe3d-64eb-4ec4-9972-79cacb62cfbf" />

Deploy your new code by clicking "Deploy"

Click on the "BUG" icon as shown above.  Then generate some data by clicking the button to the left of the "Inject" node:

<img width="1332" alt="Screenshot 2025-01-27 at 8 38 26 PM" src="https://github.com/user-attachments/assets/b4c8097b-06d3-4950-94bc-0a414fa72a51" />

The Inject node is set up to simply send a "Timestamp" to whatever node follows.  Which in this case is just a "Debug" node that displays whatever the prior node sent.  You can think about the two "nodes" as like being separate functions.  Once function generates a timestamp. It sends that data to the next connected function - a "debug" function that displays the data.  And this was all setup by just drag-n-drop.

<img width="1330" alt="Screenshot 2025-01-27 at 8 38 38 PM" src="https://github.com/user-attachments/assets/222143f8-8aa5-4472-87f8-dfa51db4911b" />

**TIME TO PONDER**

Ponder the following:

* Node-Red is written in JavaScript
* Node-Red runs inside a browser
* You had to navigate to http://localhost:1880 in a browser to use Node-Red

So we are using the browser to access an application...but that application is not on the web...it is on our laptop.

## LAB 2 - STEP 7 - SUBMISSION ITEM #8

Screenshot showing Node-Red running in your web browser.  Take a screenshot of the whole browser window in which Node-Red is running.  It should also show your "flow" with an INJECT node and a DEBUG node.  Change the operation of the INJECT node to send something other than a timestamp - maybe a message like the ubiquitous "Hello World!"

## LAB 2 - STEP 7 - SUBMISSION ITEM #9

To the best of your abilities, armed only with the knowledge you have right now, sum up what Node Red is. What the heck is going on here? 

Consider the following:

* What is NodeJS?
* What is Node Red?
* You're accessing it via a browser, but it was installed and is running on your laptop.
* What does it mean to be a "browser-based application? How is this different than say Word, Excel, or Spotify?

Write a **pro-level** written paragraph here with capital letters, punctuation, full/complete sentences/thoughts, and your PROFESSIONAL insight.

Nowhere in your paragraph should be the words "I guess", "I'm not sure but...", "I think" or any other such language that is just going to make your boss and peers not trust you. You "guess?" I can guess too...what do you KNOW. Speak with authority based on what you know and what you researched.

You wanted to be an IT Professional right? Well...here we are.


