
## Test Linux Host
1. On MGMT2
```bash
# In ansible directory
ansible linux -m command -a "hostname"
```
If everything is correct you should have output similair to
![Linux Ouput](https://drive.google.com/uc?export=view&id=13zklWjK42UFne2W7P00tG7hAcJN6X-wI)