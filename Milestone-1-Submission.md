# GitHub and Network Diagram

For this submission, the links for the needed pages in GitHub can be found below. At the time of submission for this milestone, some aspects may be in development (wiki and board)
* [Project Page](https://github.com/CSaunders220/SYS265_Final/projects)
* [Wiki Page](https://github.com/CSaunders220/SYS265_Final/wiki)
* [Issues Page](https://github.com/CSaunders220/SYS265_Final/issues)
* [Board View Page](https://github.com/users/CSaunders220/projects/4/views/1)
* [Labels Page](https://github.com/CSaunders220/SYS265_Final/labels)

The network diagram for our environment can also be seen below

![image](https://github.com/user-attachments/assets/fabea167-3426-47d6-95ed-e8185e3ed1e5)

# Successful Routing

The following screenshots and section are the proof of routing from the machines within our infrastructure. The output shown is the successful PowerShell command "Test-Connection -Count 1". In order of how they appear in the script, this tests the connection ability to the outside internet, the firewall, DC1, DC2, W1, W2, and MGMT1. When all of these complete and do not return errors, this shows that network capabilities are present between all the machines involved in milestone 1. 

### Management

![{4D91F2B7-AED5-4615-9FCE-57504060ABC5}](https://github.com/user-attachments/assets/d96420db-cde1-4c0b-81e8-56dd3ce24ce2)

### Workstation 1

![{70083548-9912-438D-AEF1-4119D92C3B39}](https://github.com/user-attachments/assets/e927597a-b630-4169-97cf-48d78f260810)

### Workstation 2

![{35BBD7E5-C94B-482C-9321-E11EFDAB7881}](https://github.com/user-attachments/assets/ab837870-fb36-4c5d-ad09-901f309a0d86)

### Domain controller 1

![{E17E87A3-DF0D-44D8-9A9B-50C1EA6D3111}](https://github.com/user-attachments/assets/01499dc7-7ff9-40b8-a224-2017ad056467)

### Domain Controller 2

![{6C4CD4C7-7F44-48CB-9DA0-28129A4D6C8A}](https://github.com/user-attachments/assets/2f2fe58c-6a2a-4dc0-bcd8-3178d26b0339)

# Workstation 1 and 2 are Domain Joined

Below are screenshots from both of the workstation's control panel showing the domain, workgroup, and hostname for both of the workstations. Both are joined to "caw.local" which is our groups domain name. 

### Workstation 1

![{BB4ADE9E-4B2F-4577-B5F6-9AA1C9423E0B}](https://github.com/user-attachments/assets/9c86ff70-e7b6-43fa-b000-8753c2e64949)

### Workstation 2

![{433EBCF2-C07F-4BD5-9B51-138589EB2630}](https://github.com/user-attachments/assets/49514e3a-20d9-46b4-8d9a-f4b67cada1fb)

# Redundant ADDS

First, we shut down DC1 in VCenter, functionally taking it offline and making it unable to server as a DC or DNS server. 

![{E400DB7A-CA5A-4383-A3F8-F64348152E33}](https://github.com/user-attachments/assets/30e920e5-8d62-4628-b1f8-8ab6e6715a41)

Once that was done, since the primary DC was turned off through VCenter, we flushed the DNs cache and used a PowerShell session to use the command "Resolve-DNSName" on firewall as a target to prove that we can still resolve hostnames with the primary DC and DNS server offline as shown below.

![{A6F752E9-BBC4-4137-8CC8-3D434902FC03}](https://github.com/user-attachments/assets/123938f5-085d-4993-a23c-7a3402e673f5)

# Recording

The link to the publicly shared google drive file for the video submission can be found below:

[Milestone 1 Recorded Submission](https://drive.google.com/file/d/1sHazMhyqHjm5xraqYQNhAxrkFQzc2Jn-/view?usp=sharing)