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

Name the Server: Run sysdm.cpl and in the Computer Name tab click on Change. Enter a relevant name for the VM, example DC or DC1.

![image](https://github.com/user-attachments/assets/042b6c35-6ee6-4583-bfcb-7f838cce21a1)


![image](https://github.com/user-attachments/assets/042b6c35-6ee6-4583-bfcb-7f838cce21a1)


Configure IP settings: Open cmd and run ipconfig to list the details of your network. Now simultaneously open Network Connections by running ncpa.cpl. Double-click your network adapter and go to Properties. Then double-click on the Internet Protocol Version 4 and select use the following IP address and put the existing IP, subnet mask and gateway you got from the ipconfig command as shown below. Then in the Preferred DNS server put the loopback IP 127.0.0.1. This is to ensure that the IP does not change when we restart the VM, since this VM will also be our DNS server. 


![image](https://github.com/user-attachments/assets/1257c7d8-87ae-48d0-85f7-77b8d86453fd)


Install ADDS (Active Directory Domain Services) Role: To install AD, go to Server Manager > Manage > Add Roles and Features. In the dialog box, click next, Role based or feature based option will be pre-selected > Click Next. In the next page the current server will be already selected, keep it as it and click Next. In the Select Server roles, tick the checkbox for Active Directory Domain Services. 

![image](https://github.com/user-attachments/assets/bc2ae27a-81ad-420f-b173-eddbc1079070)


 




# Setting up AD Connect


# Installing Exchange Server


# Configuring Exchange Hybrid