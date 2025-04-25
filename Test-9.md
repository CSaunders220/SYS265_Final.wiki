# Creating a GPO for Remote Access

- First, I created the GPO itself with the whole domain as a scope for it. I added all authenticated users as a security filter so that any user can remote between the workstations since there were no permission guidelines. 

![image](https://github.com/user-attachments/assets/597fc576-b233-4f10-91d4-f2d3b58e2e09)

- Next, I edited the new GPO and navigated to Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Windows firewall -> Global Settings -> Inbound rules. Here, I set the inbound rules to allow the RDP service.

![image](https://github.com/user-attachments/assets/b40361fe-fba4-4bd2-8490-1994fa222250)

- Next, I navigated to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Connections and enabled "Allow users to connect remotely by using Remote Desktop Services". 

![image](https://github.com/user-attachments/assets/97174590-17fe-4907-ac4f-fcc3efe4098d)

- Lastly, for the final part of the GPO I navigated to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Security and enabled "Require use of specific security layer for remote connections".

![image](https://github.com/user-attachments/assets/4c06bc5d-8e1f-4538-9167-269c63b466b2)

# Testing the GPO

- To test the policy, I first updated the group policy on one of the workstations and then attempted to start a remote session using the Windows Remote Client. I used the hostname of the other workstation to make the connection over port 22, the default SSH port.

![image](https://github.com/user-attachments/assets/1d17050c-ee40-4b68-9293-0a727ff3d1f4)

- Once I was done entering my credentials, I was able to see the desktop for the second workstation as seen below. In the screenshot the RDP windows can be seen as well as a CMD window that is displaying the hostname of the machine, all while accessing it from W1.

![image](https://github.com/user-attachments/assets/c285f382-ca22-44e7-8538-e6eb385b8ece)

