# Ansible Interactive

## Test Linux Host
1. On MGMT2
```bash
# In ansible directory
ansible linux -m command -a "hostname"
```
If everything is correct you should have output similar to
![Linux Ouput](https://drive.google.com/uc?export=view&id=13zklWjK42UFne2W7P00tG7hAcJN6X-wI)

## Test Windows Host
1. On MGMT2
```bash
# In ansible directory
ansible linux -m win_command -a "hostname" --ask-pass
```
Your output should be similar to this
![image](https://github.com/user-attachments/assets/aa907b3b-547a-4083-9fc3-9b59b245b6f8)
