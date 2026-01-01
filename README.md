# MikroTik CHR Automation Task

This project demonstrates the automation of a MikroTik Cloud Hosted Router (CHR) using Ansible, focusing on RADIUS and Hotspot services.

## Steps Taken
* **Virtualization:** Installed MikroTik CHR on VirtualBox.
* **Security:** Configured firewall rules via Winbox for management access.
* **Automation:** Automated RADIUS client configuration using Ansible and Paramiko.
* **Hotspot:** Set up a Hotspot gateway on a second virtual interface (Internal Network).
* **Export:** Generated a full `chr.rsc` configuration export for reproducibility.

## Challenges
* **Connectivity:** Troubleshooting the Ansible `network_cli` connection for RouterOS.
* **Authentication:** Resolving SSH and API authentication issues during automation.
* **Environment:** Managing file paths and collections between WSL and the Windows filesystem.

## References
* [MikroTik Documentation](https://help.mikrotik.com/)
* [Ansible RouterOS Module Docs](https://docs.ansible.com/ansible/latest/collections/community/routeros/index.html)
* [VirtualBox Networking Guide](https://www.virtualbox.org/manual/ch06.html)

---
*Project completed as part of the Network Automation Lab.*
