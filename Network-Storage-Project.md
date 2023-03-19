## ******Networking******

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

- <enter>

- “passwd” - whatever you named your user above

- <enter>

- Type your new password 

- “usermod -aG wheel” - your user’s name

- <enter>

- Then sign out and back in with your new sudo user

## ******Installing Network Manager Service (nmtui)******

- Edit the file located at /etc/netplan/00-installer-config.yaml to read the following:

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

- <enter>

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
