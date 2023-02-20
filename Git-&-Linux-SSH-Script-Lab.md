# Cloning GitHub Repo and Creating Access Token

- In order to create an access token to clone your github repository you need to go into your github > click on your profile > scroll down to developer settings > click on that > create a new fine grain token and change all the permissions for the token and your account on the token generator to read and write > allow the token to access all your repos to just make it easier.  

- ssh in to docker on management > sudo up

- Install git  > sudo apt update > sudo apt install git

- Clone your github > git clone https://github.com/IronMansDaughter/Sys-265 > copy and paste over your token

- Once cloned, you now have an empty repo > the four commands to make your file and directory changes actually appear into your github interface are > `git add .` > sometimes `git status` > `git commit -m "input whatever comment you want here"` > `git push` > you should now see these changes in your github

Make sure you spend some time on reviewing/explaining what you did with git, ssh and keys. We are raising the bar on tech journal entries.  They should actually be useful, accessible and well formatted.
