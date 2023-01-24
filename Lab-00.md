In Lab 00 we rebuilt our entire environment set up. 

********`Notes on Environment Configuration`********

- We had to assign our WAN interfaces and use the WAN IP that we were given -- Mine was 10.0.17.110

- On WKS01 we gave wks01 a static IP address of 10.0.5.100, netmask of 255.255.255.0 and a gateway and DNS of 10.0.5.2 (your fw01 LAN interface). Then we changed the host name to wks01-janelle. 

- Next we set up pfSense by navigate to https://10.0.5.2 on WKS01 and then logging in using admin/pfsense as our credentials. Through the wizard we set the hostname:fw01-janelle, the Domain: janelle.local, and the Primary DNS Server as 8.8.8.8. Didn't change password or username.

- On AD01 we used sconfig to configure the the network Settings so the IP:  10.0.5.5, Netmask: 255.255.255.0, Gateway: 10.0.5.2, the Preferred DNS: 10.0.5.2, and the Computer Name: ad01-yourname. After REBOOT!!!

- On AD01 we invoked powershell and then installed Active Directory and added a forest.

<img width="634" alt="Screenshot 2023-01-23 at 12 58 43 PM" src="https://user-images.githubusercontent.com/90567442/214114596-b6e3b870-52f0-40f3-b251-00911e3a18c8.png">

- Next we configured our Management box. From command line we used sconfig to give IP address of 10.0.5.10, the gateway of 10.0.5.2, DNS to IP of ad01(10.0.5.5), change the Hostname to mgmt01-janelle. Then we joined it to janelle.local. Next REBOOT!!! On Management you need to go to add roles and features and then add the following roles...

<img width="423" alt="Screenshot 2023-01-23 at 1 04 10 PM" src="https://user-images.githubusercontent.com/90567442/214115681-18051e66-4739-46ec-8173-374c1920b08a.png">

- Using Server Manager on mgmt01, add ad01 to the list of managed servers.

- Now onto DNS
<img width="669" alt="Screenshot 2023-01-23 at 1 05 46 PM" src="https://user-images.githubusercontent.com/90567442/214116004-409423c5-9a7d-4b60-89f0-2c94fb48ca93.png">

- Now join wks01 to the domain 
<img width="694" alt="Screenshot 2023-01-23 at 1 09 19 PM" src="https://user-images.githubusercontent.com/90567442/214116708-42a92cca-2aad-41d9-955d-d901464b3cfa.png">



********`3 Terms/Topics `********

1. sconfig - sconfig is the primary way to configure and manage common aspects of the Windows Server operating system, like Network configuration, Active Directory domain membership, and update."

2. forest - A forest is graphically presented as the border of a network with a lot of groups of computers and entities listed or connected inside it. 

3. pfSense - "pfSense is a firewall/router computer software distribution based on FreeBSD. The open source pfSense Community Edition and pfSense Plus is installed on a physical computer or a virtual machine to make a dedicated firewall/router for a network."


`Current Environment Layout`

<img width="1129" alt="Screenshot 2023-01-23 at 9 13 48 PM" src="https://user-images.githubusercontent.com/90567442/214199016-2ce04532-33a8-4cd1-91ef-08615939b250.png">
