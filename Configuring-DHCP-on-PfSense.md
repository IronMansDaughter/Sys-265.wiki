Step 1: Go onto Workstation and log into pfsense.

Step 2: Navigate to Services.

Step 3: Input the correct IP range (10.0.5.150 - 10.0.5.175), Gateway (10.0.5.2), DNS server (10.0.5.5), domain name (janelle.fisher) and select/click "Enable DHCP server on LAN interface" located near the top of the page.

Step 4: Once all info has been inputted, scroll to the bottom on the page and select the "save" button.

Step 5: Once saved, scroll to the top of the page and restart the DHCP service.

Step 6: Finally go to your IPv4 settings on your wks and select that obtain IPv4 address automatically and obtain DNS server automatically.

  `- Leave the rest blank - unless you have the correct info to add -`

<img width="864" alt="Screenshot 2023-01-28 at 12 54 40 AM" src="https://user-images.githubusercontent.com/90567442/215248828-60bd1853-f4c2-4ea2-a60f-ded272ce0010.png">
<img width="873" alt="Screenshot 2023-01-28 at 12 54 57 AM" src="https://user-images.githubusercontent.com/90567442/215248833-2137fec4-e7c9-4a70-9e7d-76898c41df49.png">
<img width="968" alt="Screenshot 2023-01-28 at 12 55 07 AM" src="https://user-images.githubusercontent.com/90567442/215248842-30b3de35-c20f-48b3-bcbc-deceda579c0b.png">
