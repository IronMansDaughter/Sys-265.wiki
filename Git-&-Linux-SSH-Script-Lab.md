# Cloning GitHub Repo and Creating Access Token

- In order to create an access token to clone your github repository you need to go into your github > click on your profile > scroll down to developer settings > click on that > create a new fine grain token and change all the permissions for the token and your account on the token generator to read and write > allow the token to access all your repos to just make it easier.  

- ssh in to docker on management > sudo up

- Install git  > sudo apt update > sudo apt install git

- Clone your github > git clone https://github.com/IronMansDaughter/Sys-265 > copy and paste over your token

- Once cloned, you now have an empty repo > the four commands to make your file and directory changes actually appear into your github interface are > `git add .` > sometimes `git status` > `git commit -m "input whatever comment you want here"` > `git push` > you should now see these changes in your github

- Also remember to make directories > mkdir new directory > and then make sure you are inside the correct directory > always ls out your files and directories that you are currently in to see where to do.

- You can make files by using echo > Ex. echo "blah - this is what appears in the file you're about to create" >> NEWFILE (This is what the file is going to be called.) > Once you create a file using this method remember to use the git commands above to push the changes onto you github

- An extra tip is that if you need to install git on management then go to "git-scm.com/download/win" and download the win64 bit version and then once installed with the default settings, you can then open it just like a regular app and cd desktop/ > now on your desktop you can clone your repo just the same as above. 

- To install git on web server  > yum install git > git --version > to check you installed the correct version of git 

# Create Key Pair

- To create a public and private key pair, just follow the screenshot below

![image](https://user-images.githubusercontent.com/90567442/220148029-0c8d49e3-6629-418e-849e-c81459897082.png)

- After do that just add, commit and push it so then your public key appears on your github repo interface. 

# Create New User Script

- In order to write the script that creates a new user and allows them to ssh in from web to docker with out entering a password, check out my repo > https://github.com/IronMansDaughter/Sys-265/blob/master/SYS265/linux/centos7/secure-ssh.sh

- Also remember to git pull on your boxes in order to keep things up to date with each other.

Link to the class lab for future reference: 
https://docs.google.com/document/d/176E9qV5ATZUmTuecYhRnYv5pcclOCEr5azYrKEeFr98/edit#
