# Ansible Project — GitHub-ready

This repository contains Ansible playbooks and roles prepared for public sharing.
Structure:

```
inventories/
  production/hosts.ini
roles/
playbooks/
ansible.cfg
requirements.yml
```

Instructions
- Copy `inventories/production/hosts.ini` to your local and adjust hosts and credentials.
- Sensitive data must be stored encrypted with `ansible-vault`.
- Run: `ansible-playbook -i inventories/production/hosts.ini playbooks/base-setup.yml`

Contributions
- This repository is intended as a template. Open an issue or PR for improvements.
