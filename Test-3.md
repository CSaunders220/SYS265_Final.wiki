# Ansible Interactive 
The purpose of this test is meant to determine if commands can be run with Ansible on both windows and linux host
## Test Hosts
1. Go to ansible directory
2. Test Linux Hosts
```bash
# In ansible directory
ansible linux -m command -a "hostname"
```
Confirm each host responds with its hostname
![Linux Ouput](https://drive.google.com/uc?export=view&id=13zklWjK42UFne2W7P00tG7hAcJN6X-wI)

2. Test Windows Hosts
```bash
# In ansible directory
# With ansible and windows you must you a 'win' command ex. win_command and win_ping
ansible linux -m win_command -a "hostname" --ask-pass
```
3. Confirm each host responds with its hostname
![image](https://github.com/user-attachments/assets/aa907b3b-547a-4083-9fc3-9b59b245b6f8)
