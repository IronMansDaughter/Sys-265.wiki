Reflection: The lab went well, no huge issues. One tiny issues with indenting when I created the compose.yaml file.  

#`Configure networking and netplan on your ubuntu system`

- To access the netplan file in order to set static ip go to CLI: sudo vi /etc/netplan/00-installer-config.yaml

![image](https://user-images.githubusercontent.com/90567442/218280256-bfb9d752-23af-429e-8eaa-4be8af502507.png)

- under the ens160: section input your box's ip address in the same format as the image above. Also don't forget to put your gateway in too!

- Remember to set dhcp6 to false.

- To set DNS set the search to your domain(janelle.local) and your addresses to your ad01 box's ip since this where DNS is running(10.0.5.5)

- Remember to "sudo netplan apply" in order to make these changes save

Link to reference article: https://www.serverlab.ca/tutorials/linux/administration-linux/how-to-configure-networking-in-ubuntu-20-04-with-netplan/


`Adding a Sudo User `

![image](https://user-images.githubusercontent.com/90567442/218280455-0747284a-8d9e-4ab9-b750-1a1f28c39128.png)
![image](https://user-images.githubusercontent.com/90567442/218280475-7e3dc3eb-bca2-4c80-bc6c-78fae6b6f139.png)

_The differences that I noticed were that if your are already logged in the user that you want to give these privileges to, then you don't need to specify your username, just literally type username. Also on Centos07 there are few lines to type then on Ubuntu._

`Frequently used docker commands `

- Docker version: tells you the version you're using

- Docker pull: downloads Docker images from the internet.

- Docker run: creates running containers from images and can run commands inside them.

- Docker ps: lists the running containers by default

- Docker stop: stops the container gracefully and provides a safe way out

- Docker restart: restart policies to control whether your containers start automatically when they exit, or when Docker restarts.

- Docker kill: kills one or more containers