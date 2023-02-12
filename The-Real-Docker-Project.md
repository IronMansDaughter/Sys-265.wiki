In this docker project we will learn how to pull an image for the application, ghost, through docker and how to run it.

# What is Ghost?
Ghost is an online blogging service that allows individuals from all around the world to post what's on there minds and connect with others. 


#Set Up
- Make sure your docker environment is happy before continuing.

- Open PowerShell and log in

- Sudo up:

     sudo -i  <enter your password>

- Next you need to ask docker to pull the image:

     docker pull ghost

- Next you need to allow port 8080 through your ubuntu firewall since that is what this application uses:

      sudo ufw allow 8000/tcp

After the image is pulled successfully, next you need to ask docker to run the container with the prebuilt image:

docker run -it --rm -p 8000:80 --name aspnetcore_sample mcr.microsoft.com/dotnet/samples:aspnetapp
The application should now be up and running and in order to access your web application just go to you browser and go to the address:

http://local.host:8000
In order to stop the web application all your need to do is go back to your PowerShell and ctrl c out of it and it was automatically stop because we asked docker earlier to remove(rm) it when we stopped it.

Link to Reference: https://hub.docker.com/_/microsoft-dotnet-samples