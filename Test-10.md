# Creating DFS Shares

the following steps were taken on the DFS machines through MGMT in order to configure the service:

- Added the DFS Namespace, DFS Replication, and File Server roles to the machine via MGMT1.
- Logged onto the machine locally and created four file:
  - C:/DFSShares
  - C:/DFSShares/Profiles
  - C:/DFSShares/Profiles/UserProfiles
  - C:/DFSShares/Profiles/ReplicatedFolders
- Created a new SMB Share for the Profiles folder and subfolders, added as a network mounted share through AD-GP
- Added the following permissions for the folders:
  - Domain Admin, Full Control
  - SYSTEM, Full Control
  - Domain Users, Read & Write
- Created a new DFS Namespace with the following settings
  - Type: Domain-based
  - Folder targets: \DFS1\Profiles\UserProfiles
  - Added DFS2 as a secondary target
- Created a new replication group called Profiles-RG
  - Added both DFS servers to the server list
  - Type: Multipurpose
  - Selected Full Mesh
  - Left default timing and chron settings
  - Added the local path for DFS1 and 2 as replication targets for both Userprofiles and ReplicatedFolders (C:\DFSShare\Profiles\*)
  - Set DFS1 as Primary member

# Mounting the Network Shares for Accessibility

### Redirecting Folders

Once all of the above steps were taken on the DFS boxes, the actual shares had to be set as network shares for the domain so that all users could access them on each computer. There also had to be a second GP for redirecting the folders for the user's profile to the new DFS.

First, I created the group policy called User Profile Replication and set the scope to be domain users. Next I edited the new GP and navigated to User Configurations > Policies > Windows Settings > Folder Redirection > Desktop and enabled the setting. I changed the folder redirect path to the new domain file share under profiles/RedirectedFolders%username%Desktop  so that each user would get a created desktop folder when logging on. 

![image](https://github.com/user-attachments/assets/be8fe3ec-b397-45d0-82ad-d48dfd0b8148)

Next, I did the same process for each of the other user folders that are created by default aka Images, Videos, Music, and Downloads.

### Mounting the DFS

The second GP that needed to be created was to mount the new DFS to each of the machines. This group policy had a scope of all authenticated users. This GPO was linked to the entire domain so that it would affect all users. First I edited the GP and navigated to User Configuration > Windows Settings > Drive Maps and created a new mapped drive. I pointed this to \\caw.local\Profiles and assigned it the letter "S" for share. Once this was completed the users could actually see their folders and profiles. 

# Testing the shares

First, I logged onto workstation 1 and created a new file on the desktop called test.txt

![image](https://github.com/user-attachments/assets/6ff3561b-73de-41a6-9aa2-14d74c10db54)

In this screenshot, you will also notice the little green indicator next to the replicated folders indicating that they are being synced to the DFS. 

Next, I switched to worstation two after saving the dile and once logged on, the desktop had a test.txt file that was the exact same as the one created on the first workstation prooving that the DFS was syncing and replicating properly across the workstations.

![image](https://github.com/user-attachments/assets/3335cd05-ef66-4567-8146-a509ed7efb8b)

![image](https://github.com/user-attachments/assets/85dfa2bf-dafd-4a79-a607-656ad51f2c0c)
