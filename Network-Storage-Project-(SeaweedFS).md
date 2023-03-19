![image](https://user-images.githubusercontent.com/90567442/226213210-00510ff5-27fe-46f8-be38-a3dfaf9c503e.png)

## ******Networking Info******                                                                                           

Ubuntu Box1 - 10.0.5.17/24

Ubuntu Box2 - 10.0.5.18/24

Gateway        - 10.0.5.2

DNS              -  10.0.5.5

## ******Setting up Ubuntu Boxes******

- Set box to your LAN

- Power on your VM

- Launch Web Console

`Setting up a sudo user on Ubuntu Box`

- “useradd” - whatever name your want your user to be called

- enter

- “passwd” - whatever you named your user above

- enter

- Type your new password 

- “usermod -aG wheel” - your user’s name

- enter

- Then sign out and back in with your new sudo user

## ******Installing Network Manager Service (nmtui)******

- Instead of setting everything up through nmtui, you could also find the /etc/netplan/00-installer-config.yaml file and then change you setting accordingly.

Example Image:

![image](https://user-images.githubusercontent.com/90567442/226213646-ba0f30f1-113e-4389-99bb-f1a197bc1788.png)

`Continuing on with nmtui`

- Edit the file located at /etc/netplan/00-installer-config.yaml to read the following:

![image](https://user-images.githubusercontent.com/90567442/226212691-9b197c9c-509e-4e86-adee-b5d083c60759.png)


`Run the following commands to restart the network services:`

- Systemctl restart systemd-networkd

- Systemctl restart NetworkManager

`Run the following command to install, enable, and start the nmtui service`

- sudo apt-get install network-manager

- cat <<EOF >/etc/NetworkManager/conf.d/allow-ethernet.conf

- [keyfile] 

- unmanaged-devices=*,except:type:wifi,except:type:gsm,except:type:cdma,except:type:ethernet

- EOF

- Systemctl enable NetworkManager

- Systemctl reload NetworkManager

- Systemctl start NetworkManager

`Configure Network `

- Open nmtui - type “nmtui”

- enter

- Navigate to the network configuration section

`Set Network using the given network details below`

- IP Address - 10.0.5.17/24

- Gateway - 10.0.5.2

- DNS - 10.0.5.5

- Search domain “yourname.local”

- Hint: Remember to add /24 after your IP to prevent issues

`Save this work and then navigate to the “Set Hostname” feature.`

- Set your new hostname to, “UBS-yourname.local”

`Once your network is configured, run the following command to restart and confirm your networking information:`

- Systemctl reload NetworkManager

- Use command “ip addr” to confirm your network settings. 

## ********Installing SeaweedFS********

`Prerequisites:`

- A server running Ubuntu 20.04 server.

- A root password is configured on the server.

`Before Install:`

- apt-get update -y

- apt-get install build-essential autoconf automake gdb git libffi-dev zlib1g-dev libssl-dev unzip -y

- apt-get install golang -y

`Installation:`

- git clone https://github.com/chrislusf/seaweedfs.git

- cd ~/seaweedfs

- make install

- cp ~/go/bin/weed /usr/local/bin/

- weed version (this command verifies the installation of SeaweedFS)

## ******Create a Systemd Service File for Master******

- nano /etc/systemd/system/seaweedmaster.service

- Add the following lines

![image](https://user-images.githubusercontent.com/90567442/226212299-f95f7ac5-30c8-4356-8002-cc863b108012.png)

- systemctl daemon-reload

- systemctl start seaweedmaster

- systemctl enable seaweedmaster

- systemctl status seaweedmaster

## ******Create and Start Volume Servers******

`Volume 1`

- mkdir /mnt/{vol1,vol2}

- nano /etc/systemd/system/seaweedvolume1.service

- Add the following lines:

![image](https://user-images.githubusercontent.com/90567442/226212378-d04f72f0-da1c-4e9a-8d6b-e7c63f6c9126.png)


- systemctl daemon-reload

- systemctl start seaweedvolume1.service

- systemctl enable seaweedvolume1.service

- systemctl status seaweedvolume1

`Volume 2`

- nano /etc/systemd/system/seaweedvolume2.service

- Add the following lines:

![image](https://user-images.githubusercontent.com/90567442/226212445-2fcf9688-330e-4ced-a1fd-285391a30e76.png)


- systemctl daemon-reload

- systemctl start seaweedvolume2.service

- systemctl enable seaweedvolume2.service

- systemctl status seaweedvolume2

## ******Write a Sample File to the Volume******

- curl http://localhost:9333/dir/assign

- You should see: {"fid":"7,016bad1bc0","url":"69.87.216.36:8080","publicUrl":"69.87.216.36:8080","count":1}

- curl -F file=@/root/file1.png http://69.87.216.36:8080/7,016bad1bc0

- You should see: {"name":"file1.png","size":74912,"eTag":"7a6511cbeda98ca00346544ca2968046"}

- curl http://69.87.216.36:9333/dir/lookup?volumeId=7

- You should see: {"volumeId":"7","locations":[{"url":"69.87.216.36:8080","publicUrl":"69.87.216.36:8080"}]}

## ******Accessing SeaweedFS******

- You can now access your SeaweedFS using the URL http://your-server-ip:8080/7,016bad1bc0 to view the file you stored in SeaweedFS object store

- The screen should look something like the photo below:

Example Image:

![image](https://user-images.githubusercontent.com/90567442/226212635-313f3834-5159-47db-92af-c13667bfafd2.png)
