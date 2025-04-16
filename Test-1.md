# Redudant AD

Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.

First, Verify Both DCs Are Operational in MGMT1
Login to MGMT1
Open PowerShell and run:
Get-ADDomainController -Filter * | Select-Object Name, IPv4Address, Site, IsGlobalCatalog

![image](https://github.com/user-attachments/assets/9a273a08-936f-4a98-a7ed-914dafb71444)

test W1 connection

![image](https://github.com/user-attachments/assets/88bf2c4e-95ea-4a7d-830a-a448166dfcc7)

we shut down DC1 in VCenter, functionally taking it offline and making it unable to server as a DC or DNS server.

![{E400DB7A-CA5A-4383-A3F8-F64348152E33}](https://github.com/user-attachments/assets/30e920e5-8d62-4628-b1f8-8ab6e6715a41)

Once that was done, since the primary DC was turned off through VCenter, we flushed the DNs cache and used a PowerShell session to use the command "Resolve-DNSName" on firewall as a target to prove that we can still resolve hostnames with the primary DC and DNS server offline as shown below.

![{A6F752E9-BBC4-4137-8CC8-3D434902FC03}](https://github.com/user-attachments/assets/123938f5-085d-4993-a23c-7a3402e673f5)

# Recording

The link to the publicly shared google drive file for the video submission can be found below for Milestone one which proves the Redundancy:

[Milestone 1 Recorded Submission](https://drive.google.com/file/d/1sHazMhyqHjm5xraqYQNhAxrkFQzc2Jn-/view?usp=sharing)