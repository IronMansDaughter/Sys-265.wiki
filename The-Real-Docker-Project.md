In this docker project we will learn how to pull an image for the application, ghost, through docker and how to run it.

# What is Ghost?
Ghost is an online blogging service that allows individuals from all around the world to post what's on there minds and connect with others. 


# Set Up
- Make sure your docker environment is happy before continuing.

- Open PowerShell and log in

- Sudo up:

      sudo -i  <enter your password>

- Next you need to ask docker to pull the image:

      docker pull ghost

- Next you need to allow port 8080 through your ubuntu firewall since that is what this application uses:

       sudo ufw allow 8080/tcp
 
- After the image is pulled successfully, you need to create a vim file called compose.yml:

      vi compose.yml

- Inside that new file you need to copy over the preexisting data(see image below)

![image](https://user-images.githubusercontent.com/90567442/218343765-ec62e62a-65b5-4763-882d-4df872710d27.png)

- Now that you've made the file and changed the sql password you can write and quit the file. 

- Next you need to tell to docker to compose the file.

      docker-compose up

- Once docker-compose has ran and everything is up and running you need to go to your browser and locate the website:

     http://local.host:8080     - Ex. http://docker01-janelle:8080

![image](https://user-images.githubusercontent.com/90567442/218343957-5d1ed62f-bd0b-40ce-9e81-4da1c6c84a37.png)

- Now that you are on there site you would usually be able to use it, however they are rebuilding their site currently and it will be back up and running shortly. 


Link to Reference: https://hub.docker.com/_/ghost