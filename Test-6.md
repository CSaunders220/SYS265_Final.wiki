### Linux Admin Group and AD User Permissions

# Requirement

Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).

# Pre-Test Implementations

- Domain joined util-caw to caw.local
- Networked all boxes and made sure communication was possible between machines

# Sudo Group Creation and Settings

- Firstly, we created the security group in the AD called "linux-admins" and added the three domain admin accounts to it so that they will be able to access the sudo permissions. 

![image](https://github.com/user-attachments/assets/8526e58c-a6e0-499a-a445-52c082a8d2af)

- Next, on the domain joined util machine running RockyOS we added the line shown in the screenshot below to the sudoers file in /etc/

![image](https://github.com/user-attachments/assets/48cc095b-8258-4a09-8ef1-fa36874f7e89)

- Lastly, to test this, we exited from the default privileged user account, changed to a domain admin account, and attempted to call a command using sudo to make sure that the permissions were synced and the members of the group in the AD could sudo on the domain joined linux machines. Below is a screenshot showing this in the util machine. 

![image](https://github.com/user-attachments/assets/041e851e-1600-4f43-9bdb-bc967c5323f6)


