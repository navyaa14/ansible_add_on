
---

# 📄 2. README for **ansible-addon (BEGINNER FRIENDLY)**

```markdown
# Ansible Basic Service Automation (Beginner)

This is a beginner-friendly Ansible project that automates basic service management tasks.

## 🚀 Features

- Installs SSH server
- Starts SSH service
- Enables SSH to start on boot

## 🛠️ Tech Used

- Ansible (Beginner Level)
- YAML playbooks
- Linux service management

## 📂 Files

- `inventory` → defines target hosts
- `service_setup.yml` → main playbook

## ▶️ How to Run

```bash
ansible-playbook -i inventory service_setup.yml --ask-become-pass
