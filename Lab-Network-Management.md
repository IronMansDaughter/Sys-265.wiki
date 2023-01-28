`Tech Journal for Network Management`

`Step 1: `

    - Enable SNMP on pfsense under services and make sure to restart by clicking button on top
    - Make sure to bind to the LAN


`Step 2:`

    - Configure nmon through nmtui to say IP addr = 10.0.5.11/24, DNS’s IP, add domain to the search suffix in network, hostnamed, nmon01-yourname, records, sudo named user
    - Install SNMP: "sudo yum install net-snmp-utils"
    - Test by nslookup 10.0.5.2
    - Input snmpwalk -Os -c SYS265 -v2c fw01-janelle system


`Step 3:`

    - Install SNMPD (a SNMP Server) on web01 - "sudo yum install net-snmp-utils net-snmp"
    - cp the snmpd.conf by going into the snmp directory(cd snmp) and then copying and then delete the original file
    - Next few steps in picture below

<img width="641" alt="Screenshot 2023-01-28 at 1 17 13 AM" src="https://user-images.githubusercontent.com/90567442/215250220-ed378797-1dcc-4947-b014-518e8cd8b75c.png">


`Step 4:`

    - install the SNMP Service Feature on AD01 using Server Manager on MGMT - manage - add features and roles and then install the correct one


`Step 5:`

    - install the SNMP-Tools Remote Administration Feature on MGM01 - manage - add features and roles and then install the correct one


`Step 6:`

    - Enable Remote Management on AD01
    - ssh remote PowerShell session with AD01 from mgmt01.
    - Next step see below in screenshot
<img width="588" alt="Screenshot 2023-01-28 at 1 20 58 AM" src="https://user-images.githubusercontent.com/90567442/215250370-05f0db6c-22f5-45af-ae5c-857318b24b24.png">


`Step 7:`

<img width="540" alt="Screenshot 2023-01-28 at 1 21 47 AM" src="https://user-images.githubusercontent.com/90567442/215250389-7c66b4ea-8938-4658-a9fa-556b9c117433.png">

    - Use the tcpdump to make a connect between nmon and web01 - while web01 is listening go to your nmon box located on your management box and then input the last query to web01 - "snmpwalk -Os -c SYS265 web01-janelle system" - then go back to the web01 box in order to see the results from the tcpdump.

<img width="536" alt="Screenshot 2023-01-28 at 1 22 19 AM" src="https://user-images.githubusercontent.com/90567442/215250498-be6e75f2-d382-4f51-9547-882ad7dff57c.png">

 
`How to Allow SNMP ports in Redhat/CentOS 7`

<img width="1154" alt="Screenshot 2023-01-28 at 12 17 04 AM" src="https://user-images.githubusercontent.com/90567442/215243581-1d294253-64a1-457f-8e3b-ae6d08699bbd.png">


`Important Things to Remember`

systemctl start snmpd

systemctl restart snmpd

`Current Environment Layout`

<img width="1135" alt="Screenshot 2023-01-28 at 1 44 01 AM" src="https://user-images.githubusercontent.com/90567442/215251247-4ce7b02f-05d7-46a1-8029-e7d6e1407166.png">
