# Use Privileged Identity Management (PIM) for Groups

Privileged Identity Management (PIM) for Groups is a feature in Microsoft Entra ID that allows organizations to manage, control, and monitor access to Microsoft 365 Groups and security groups with elevated privileges. It extends the capabilities of PIM beyond roles to group memberships, enabling just-in-time access and governance for sensitive group-based access.

## Key Benefits of PIM for Groups

* Just-in-Time Access: Users can be assigned eligible membership to a group and activate it only when needed, reducing standing access.
* Approval Workflow: Group membership activation can require approval from designated approvers, adding a layer of control.
* Time-Bound Access: Access can be limited to a specific duration, automatically removing users after the time expires.
* Audit and Alerts: All activations and changes are logged, and alerts can be configured for suspicious or unexpected activity.
* Access Reviews: Periodic reviews can be scheduled to ensure only the right users retain access.
* Integration with Role Assignments: Useful when group membership controls access to resources like SharePoint sites, Teams, or role-based access in Azure.


## Limitations of PIM for Groups

* Licensing Requirements: Requires Microsoft Entra ID P2 
* Limited to Cloud Groups: Only works with cloud-managed groups on-premises synced
* No Nested Group Support: PIM doesn’t support activation for nested group memberships

## Implement PIM for Groups

Here let's take an example of an Exchange Engineer who needs the Exchange Admin role and also needs the ability to Hard/Soft delete emails using Defender. As such, the Exchange engineer needs to have:

* The Exchange Admin Entra role
* The Search & Purge role from Defender 

### Create a group 

1. Go to Entra ID > Groups > New Group > Security or Microsoft 365
2. Enable "Microsoft Entra roles can be assigned to the group"
3. Create the group. Don't add any roles, members or owners.
4. Open the Group > Select "Privileged Identity Management" and choose "Enable PIM for this group"

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/fbb4af98-5e3b-40c7-9d88-91359bbde00b" />

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/42e750e4-94d4-4148-8182-c8c39359294d" />

### Assign the Exchange Entra Role

1. Go to "Assigned Roles" > "Eligible Assignments" > "Add Assignment"
2. Select the "Exchange Admin" role
3. Set the assignment type and select Assign

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/2ea56bfb-a2a2-4d48-af05-c509a5afa2c4" />

<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/1558c128-b482-4fec-a3a2-f8f0713f720f" />

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/6a3e1529-49fb-4671-967d-89ae2aa0dda4" />

<img width="799" height="868" alt="image" src="https://github.com/user-attachments/assets/13ae850f-139e-4b8e-b43d-5af2fb4a328b" />



### Create and assign the "Search & Purge" Defender role

1. Go to Defender > Permissions > Microsoft Defender XDR (Roles)
2. Create a new role
3. Under Permissions > Security Operations > enable "Email & Collaboration advanced actions (manage)"
4. Under Assignments > Add Assignment. Under Employees > select the "Exchange L3" group created in Entra
5. Click Next and Submit



<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/79caa5d3-add2-4cd0-af6f-967c41d6f285" />

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/129954c3-1b99-4072-92fe-3105181b2f95" />

<img width="900" height="550" alt="image" src="https://github.com/user-attachments/assets/d89b5e55-7e08-478f-bec6-9f5db760a8f1" />


### Assign Eligible membership to the Entra Role

1. Open the PIM Group > Privileged Identity Management > Eligible Assignments > Add assignment 
2. Select the role as "Member" > and add the Exchange engineer as the member
3. Set the assignment as Eligible and Save
4. To configure activation duration or approval workflow, go to "Privileged Identity Management" > Settings > Member. For this tutorial, we are going with the defaults. 


<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d1ce8152-ff1e-49db-b857-540526469048" />

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/90667964-fa58-4096-b988-2b163d590b9f" />

<img width="550" height="400" alt="image" src="https://github.com/user-attachments/assets/1ebb0ec5-06af-47e6-afaa-8ad1996177e4" />


### Activating the PIM role as a User

1. Go to portal.azure.com > Privileged Identity Management
2. Under Tasks > My Roles
3. Under Activate > Groups
4. You will see the Group listed > click Activate 
5. Provide a justification and click Activate

<img width="1897" height="600" alt="image" src="https://github.com/user-attachments/assets/1a379d25-632e-4497-9ce4-97ed5dbf8c0e" />

<img width="710" height="923" alt="image" src="https://github.com/user-attachments/assets/4b4f4688-fc7e-4f29-b680-8ed97de4c6c7" />


### Validation


##### Behavior before activating the PIM role:

<img width="1283" height="781" alt="image" src="https://github.com/user-attachments/assets/f0e9c913-9ede-416e-8311-b45513030877" />

<img width="1141" height="775" alt="image" src="https://github.com/user-attachments/assets/bcd2becf-c1c0-4a96-bc1d-4325e9434445" />

<img width="1203" height="815" alt="image" src="https://github.com/user-attachments/assets/72dc9701-8d1d-4db2-9a63-4df0f54edc34" />


##### Behavior after activating the PIM role:



