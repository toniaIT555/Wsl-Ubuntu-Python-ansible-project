# Wsl-Ubuntu-Python-ansible-project
My first ansible project. Pinged my Mac book using Ubuntu in my windows machine and also 
created a folder named ansible-practice on my Mac desktop via my windows terminal using Ubuntu 

# Ansible Connection: Windows WSL to MacBook Pro

## Project Overview
This project demonstrates how I connected my Windows laptop to my MacBook Pro using Ansible over SSH.

- **Control Node:** Windows Laptop (WSL / Ubuntu)
- **Managed Host:** MacBook Pro
- **Connection:** SSH
- **Tool:** Ansible
- **Result:** SUCCESS (ping / pong)

## What I Did
1. Enabled Remote Login (SSH) on the MacBook Pro
2. Verified SSH connectivity from Windows WSL
3. Installed Python 3 on the MacBook Pro
4. Installed Ansible inside WSL on Windows
5. Created and configured the Ansible inventory file
6. Ran the Ansible ping module to test the connection

## Inventory File
File: `ansible-inventory`

```ini
[mac]
macbook ansible_host=MACBOOK_IP_ADDRESS ansible_user=YOUR_MAC_USERNAME ansible_python_interpreter=/usr/local/bin/python3
```

> Note: The real IP address and username have been hidden for security. No password is stored in this repository.

## Command Used
```bash
ansible -i ansible-inventory mac -m ping --ask-pass
```

- `-i ansible-inventory` = uses my inventory file
- `mac` = the host group
- `-m ping` = runs the Ansible ping module
- `--ask-pass` = prompts for the SSH password

## Result
```text
macbook | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

## Skills Learned
- SSH connectivity
- WSL / Ubuntu
- Ansible inventory configuration
- Remote host management
- Python interpreter path configuration
- Troubleshooting Ansible connections

## Conclusion
Ansible is successfully communicating with my MacBook Pro over SSH. This is my first hands-on Ansible automation project!
