# Step 5 ‐ Push Local Repo Changes to GitHub

Let's sync your local repo to your remote repo on GitHub.

## Sync Your Repos

Right now we have tracked/committed changes in our local repo, but those changes are not yet reflected in the remote repo on GitHub.

We ran the command:

```
git status
```

And saw this:

```
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

The message says that to "publish your local commits" we must use the command "git push."

Let's do that:

```
git push
```

Type in your username/password for GitHub.  You should get an error message similar to this:

```
jaxberg@Joes-MacBook-Pro inet4031-module2-lab2 % git push  
Username for 'https://github.com': axbjos
Password for 'https://axbjos@github.com': 
remote: Support for password authentication was removed on August 13, 2021.
remote: Please see https://docs.github.com/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls for information on currently recommended modes of authentication.
fatal: Authentication failed for 'https://github.com/axbjos/inet4031-module2-lab2.git/'
jaxberg@Joes-MacBook-Pro inet4031-module2-lab2 % 

```

GitHub does not allow the use of passwords on the command line to access a GitHub account.

Later on in the semester we'll learn how to use SSH crypto-keys to set this up, but for now we are going to set up a "personal access" token.

Go to GitHub and click on "Settings"

<img width="1764" alt="Screenshot 2025-01-27 at 7 04 22 PM" src="https://github.com/user-attachments/assets/887b630b-16ec-4db3-9ce0-872a688df4c5" />

Scroll down to "Developer Settings"

<img width="1749" alt="Screenshot 2025-01-27 at 7 05 52 PM" src="https://github.com/user-attachments/assets/d9fc3f39-8f17-468e-a963-8dfe40d92a20" />


Click on "Personal Access Tokens" and select "Classic"

<img width="1119" alt="Screenshot 2025-01-27 at 7 06 45 PM" src="https://github.com/user-attachments/assets/1887d562-b867-41d2-b490-9efa84fecdb0" />

Click on Generate New Token and once again click "Classic Token"

<img width="1765" alt="Screenshot 2025-01-27 at 7 07 48 PM" src="https://github.com/user-attachments/assets/26268467-1219-4f08-a4c9-10dc2cf892b2" />

Now fill out information about the Personal Access Token.

Passwords are inherently insecure, plus it is difficult to deal with two-factor authentication via the command line, so there are two options:

* Use SSH Keys (which we'll learn about later)
* Use a Personal Access Token

The Personal Access Token will be SOLELY for command line operations.  It can be defined granularly.

Tokens like these usually have an expiration date set.  GitHub does give you the option to set a token that never expires, but I wouldn't set it that way personally.

Passwords, tokens, keys, should never last forever.  RIGHT Cybersecurity People?

I usually set a token per semester and have it expire like a week or so after semester end (make sure to click the "repo" box, giving the token rights to use the repo):

<img width="1763" alt="Screenshot 2025-01-27 at 7 10 07 PM" src="https://github.com/user-attachments/assets/1dff6695-2d26-459d-b6d3-81b4bf7196b6" />


Scroll down until you see the "Generate Token" button and click it:

<img width="1037" alt="Screenshot 2025-01-27 at 7 14 22 PM" src="https://github.com/user-attachments/assets/ea69c87a-14cc-40e9-9443-d309ebcec84a" />


GitHub will now display the token.  **THIS IS THE ONLY TIME YOU WILL SEE THE TOKEN**. You will not be able to go back and view afterward.  Copy it NOW!!! Immediately copy the token and put it into a text document or note on your laptop for safe keeping.

<img width="1758" alt="Screenshot 2025-01-27 at 7 15 44 PM" src="https://github.com/user-attachments/assets/c962b744-ba41-443b-8b06-4b237ca6b1f5" />

Now let's try to publish our changes to the repo again:

```
git status
```

then...

```
git push
```

then put in your credentials (username and the Access Token you just set up)

<img width="1184" alt="Screenshot 2025-01-27 at 7 18 36 PM" src="https://github.com/user-attachments/assets/72d65024-20c4-4f56-8dd6-84dafe41c4c9" />

The message is basically saying that the push/publish was a success. If you get an error you did something wrong.

Now open up a browser and access the online repo again (refresh it):

<img width="1735" alt="Screenshot 2025-01-27 at 7 20 11 PM" src="https://github.com/user-attachments/assets/e1ad0dc6-c0a3-4736-ab60-735020c74550" />

Complete! You should see that the two files were pushed out to the remote repo on GitHub.

## LAB 2 - STEP 5 - SUBMISSION ITEM #5

Add a screenshot of your GitHub repo in which the two added files can be seen similar to the above example.


