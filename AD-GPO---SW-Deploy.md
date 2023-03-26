# Creating an OU via powershell

Command = `New-ADOrganizationalUnit -Name "What ever name you want" -Path "DC=domain,Dc=domain"`

Example:
![image](https://user-images.githubusercontent.com/90567442/227801500-cd54ccf6-6afa-4986-95b7-fe33f25bf34c.png)

# Deleting an OU via powershell

Command = Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=janelle,DC=local" -Recursive

Example:
![image](https://user-images.githubusercontent.com/90567442/227803103-7a523d84-8a5e-4140-875d-8e8a4df6669b.png)

# Moving Items to a new OU

Gui 

# Searching the Event Log using Powershell

Command = `Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Application Management Group Policy'; Level=4}`

Example:
![image](https://user-images.githubusercontent.com/90567442/227801539-0243b4fa-bf22-42f0-a848-474ca1f0f365.png)
