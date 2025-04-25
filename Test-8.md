# Creating a GPO for the Wallpaper

- Firstly, I created a GPO linked to the domain as a whole that applied to all authenticated users and computers in the domain. This GPO was linked to the domain as a whole as seen below in the GPO list for the domain.

![image](https://github.com/user-attachments/assets/60962440-0c65-4e0a-b3bf-d3b83d5c89bb)

- Next, I created a SMB file share on MGMT1 and mounted drive that has read permissions for all users on the domain. This is where I would store the desktop background of choice so that the domain computers can access it from all locations. The screenshot below is shown from MGMT1 file explorer:

![image](https://github.com/user-attachments/assets/c1c5958d-4570-4d2f-9ac8-fac95192c2a5)

- Finally, I returned to the edit menu for this GPO and navigated to User Configuration -> Policies -> Administrative Templates -> Desktop -> Desktop -> Desktop Wallpaper and enabled this setting. The path that I directed the file to was the domain share for the background folder and the specific JPEG.

![image](https://github.com/user-attachments/assets/ca17d177-e7bd-4d74-b621-a2bc84c37d37)

- After all this, I logged onto W1 and checked the background of the desktop for all users. A screenshot of the entire desktop can be seen below.

![image](https://github.com/user-attachments/assets/a4574427-88eb-42b0-b2e0-9a6e4b20cf80)
