In this docker project we will learn how to pull an image for the application, aspnetapp, through docker and how to run it. 

# What is aspnetapp?

- aspnetapp is a simple web application that can be ran through a container in docker. Once everything is set up, running, and you have located the browser to the correct address, you'll be greeted with a web page that provides information about your set up. It tells the user what version of .NET they're running, their operating system, the processor architecture, the CPU cores, if it's containerized, who the user is, the cgroup memory limit, the cgroup memory usage, the available GC memory, the hostname and server IP address of your inet. - Please refer to the image below - Now let's get into how to install it...

`Example Image`

![image](https://user-images.githubusercontent.com/90567442/218493287-7aeae8aa-54e0-4abd-a5fc-1f3467c6dbd9.png)


# Set Up

- Make sure your docker environment is happy before continuing.

- Open PowerShell and log in

- Sudo up:

      sudo -i  <enter your password>

- Next you need to ask docker to pull the image:  

      docker pull mcr.microsoft.com/dotnet/samples:aspnetapp

- Next your need to allow port 8000 through your ubuntu firewall since that is what this application uses:

      sudo ufw allow 8000/tcp

- After the image is pulled successfully, next you need to ask docker to run the container with the prebuilt image: 

      docker run -it --rm -p 8000:80 --name aspnetcore_sample mcr.microsoft.com/dotnet/samples:aspnetapp

- The application should now be up and running and in order to access your web application just go to you browser and go to the address:

      http://local.host:8000

- In order to stop the web application all your need to do is go back to your PowerShell and ctrl c out of it and it was automatically stop because we asked docker earlier to remove(rm) it when we stopped it. 

Link to Reference: https://hub.docker.com/_/microsoft-dotnet-samples
