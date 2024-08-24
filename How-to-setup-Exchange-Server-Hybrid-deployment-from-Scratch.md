# Requirements:
At least 2 VMware or Hyper-V virtual machines. 3, if you want to add a client machine.

* A custom domain (optional) 

* 2 Windows 2012 R2 or Windows 2016 Datacenter edition servers. One to install the Domain Controller (DC) and the other to install Exchange Server. [Windows Server 2016 ISO](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2016?msockid=1e825a2dad9464f405984ef5ac92651d)

* Exchange 2016 CU 23 [Exchange Server 2016 CU 23 ISO](https://www.microsoft.com/en-us/download/details.aspx?id=104132)

* Windows 10/11 for the client machine [Download Windows 11 ISO](https://www.microsoft.com/software-download/windows11?msockid=1e825a2dad9464f405984ef5ac92651d)


# Create the VMs:
For the DC, create a virtual machine with at least 8 GB of RAM, 2 CPU cores and 25 GB disk space. You can reduce the RAM to 4 GB once Windows Server is installed and promoted to DC if you do not have enough resources on the host machine.  

For the Exchange Server, create a virtual machine with at least 8 GB (16 GB preferably) of RAM, 2 CPU cores and 50 GB of disk space.  

# Setting up the Domain Controller 
For the purpose of this tutorial, we will be installing Windows 2016 Datacenter edition. Once Windows is installed, we need to add the Active Directory Domain Services role on the server. Follow the below steps in order:

* Name the Server: Run sysdm.cpl and in the Computer Name tab click on Change. Enter a relevant name for the VM, example DC or DC1. Click Ok and restart the machine.

<img src="https://github.com/user-attachments/assets/d1004f4c-7660-4a4f-ba32-4c3c87d436be" width=40% height=30%>


* Configure IP settings: Open cmd and run ipconfig to list the details of your network. Now simultaneously open Network Connections by running ncpa.cpl. Double-click your network adapter and go to Properties. Then double-click on the Internet Protocol Version 4 and select use the following IP address and put the existing IP, subnet mask and gateway you got from the ipconfig command as shown below. Then in the Preferred DNS server put the loopback IP 127.0.0.1. This is to ensure that the IP does not change when we restart the VM, since this VM will also be our DNS server. 


![image](https://github.com/user-attachments/assets/452fc595-6807-42a1-a97c-f3660dd1d095)

* Install ADDS (Active Directory Domain Services) Role: To install AD, go to Server Manager > Manage > Add Roles and Features. In the dialog box, click next, Role based or feature based option will be pre-selected > Click Next. In the next page the current server will be already selected, keep it as it and click Next. In the Select Server roles, tick the checkbox for Active Directory Domain Services. 

<img src="https://github.com/user-attachments/assets/bc683017-4ff9-4a95-af9b-099c282b3ae7" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/a7b0f983-3ece-4e06-86ec-5ffa1e5a10d8" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/7460393a-1139-4249-952e-9818bb242632" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/38d581dc-c35e-4603-bb4d-2ea3fb7400ad" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/853e0ff0-4315-4263-acd6-cfb87cde1c51" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/0f0a0dd0-7917-41db-8b1c-23e393a575c8" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/8a55399f-ae9b-430c-bcd6-6100202df509" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/0953c71b-e5b3-4f47-87d8-58b929eaab97" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/a18321ab-8450-4733-a621-ead1978fecaf" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/8de8802c-0685-4112-b5da-60ff15cfc72e" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/4568448a-2a4c-4198-9eab-42a1d3c53868" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/9c2c7510-4369-4ede-b5e2-6b220befff4a" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/c6f31b32-dbe8-47d3-992d-0e2853db461e" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/f38cc62c-f2e3-42c8-92fb-c1311c3fe3a8" width=50% height=30%>

<img src="https://github.com/user-attachments/assets/49bcb210-db3d-40a0-9cbf-0dea01f17487" width=50% height=30%>

Reboot the machine and login to the Domain:

<img src="https://github.com/user-attachments/assets/d9567bbb-9182-46f6-ab09-c1d7b743a3de" width=50% height=30%>

![image](https://github.com/user-attachments/assets/52abb887-3c81-4c0e-80b4-a9957ad8b51a)

![image](https://github.com/user-attachments/assets/712fe3ca-34b4-40e2-a0a4-3abb22a92839)

At this point we are done with installing Active Directory with domain as idiotbox.com. We can now create the users or groups if required. We can now proceed with the installation of Exchange Server. 


***

# Installing Exchange Server


# Setting up AD Connect





# Configuring Exchange Hybrid