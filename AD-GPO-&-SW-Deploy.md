# Creating an OU via powershell

Command = `New-ADOrganizationalUnit -Name "What ever name you want" -Path "DC=domain,Dc=domain"`

Example:
![image](https://user-images.githubusercontent.com/90567442/227801500-cd54ccf6-6afa-4986-95b7-fe33f25bf34c.png)

# Deleting an OU via powershell

Command = Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=janelle,DC=local" -Recursive

Example:
![image](https://user-images.githubusercontent.com/90567442/227803103-7a523d84-8a5e-4140-875d-8e8a4df6669b.png)

# Moving Items to a new OU

`Gui` 

In order to move objects like users, computers, etc, all you need to do is navigate yourself to the active directory users and computers and then right click on the object you wish to move. Then select the option move and then finally choose where you need that object to move; different options could be a folders, an OUs, etc. 

![image](https://user-images.githubusercontent.com/90567442/227977652-0248807e-596d-4a82-a378-a2540be45b4d.png)


# Searching the Event Log using Powershell

Command = `Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Application Management Group Policy'; Level=4}`

Example:
![image](https://user-images.githubusercontent.com/90567442/227801539-0243b4fa-bf22-42f0-a848-474ca1f0f365.png)
