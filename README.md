# AWS Ansible Configuration Management

Automate Linux server setup on AWS using Ansible.
This project provisions a remote EC2 web server and configures it automatically with an Ansible playbook.

## Overview

This project demonstrates configuration management using Ansible on AWS EC2.

- Control node: EC2-1 running Ansible.
- Target node: EC2-2 running Ubuntu.
- Automation target: Nginx installation and service management.
- Verification: SSH, Ansible ping, playbook run, and browser check.


## Why this project

This is a practical DevOps workflow that shows:

- Infrastructure access on AWS.
- SSH-based automation.
- Inventory-driven server management.
- Idempotent configuration with Ansible.
- Real remote server provisioning, not local-only demo work.


## Architecture

```text
Laptop
  ↓ SSH
EC2-1: Ansible Control Node
  ↓ SSH
EC2-2: Ubuntu Web Target
  ↓ HTTP
Browser Verification
```


## Tech Stack

- AWS EC2
- Ubuntu Server
- Ansible
- SSH
- Nginx


## Project Highlights

- Two EC2-based DevOps workflow.
- Ansible inventory file for host management.
- Playbook-driven installation and service control.
- Secure SSH access using AWS key pair.
- HTTP validation using Nginx default page.


## What Ansible Does Here

The playbook:

- updates apt cache,
- installs Nginx,
- starts the service,
- enables it on boot,
- verifies the service status.


## Files

```text
ansible-project/
├── ansible.cfg
├── inventory.ini
└── playbook.yml
```


## Inventory Example

```ini
[web]
web-target ansible_host=PRIVATE_IP_OF_EC2_2 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/devops-key.pem

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```


## Playbook Example

```yaml
---
- name: Configure target server
  hosts: web
  become: true

  tasks:
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Start and enable nginx
      ansible.builtin.systemd:
        name: nginx
        state: started
        enabled: true

    - name: Check nginx status
      ansible.builtin.command: systemctl is-active nginx
      register: nginx_status
      changed_when: false

    - name: Show nginx status
      ansible.builtin.debug:
        var: nginx_status.stdout
```


## How to Run

### 1. Install Ansible on EC2-1

```bash
sudo apt update
sudo apt install -y ansible
ansible --version
```


### 2. Test SSH and inventory

```bash
ansible web -m ping
```


### 3. Run the playbook

```bash
ansible-playbook playbook.yml
```


### 4. Verify service

```bash
ansible web -m shell -a "systemctl status nginx --no-pager"
ansible web -m shell -a "curl -I http://localhost"
```


## Expected Result

A remote Ubuntu EC2 server is configured automatically with Nginx installed, running, and enabled on boot.

## Screenshots Included

- AWS EC2 instances
- Security groups
- Ansible version
- Ping test
- Playbook run
- Nginx status
- Browser verification


## Learning Outcome

This project shows how to:

- manage remote servers with Ansible,
- structure an inventory file,
- write a reusable playbook,
- use AWS EC2 as real infrastructure,
- validate configuration end to end.


## Conclusion

This project is a clean example of practical DevOps automation using AWS and Ansible. It demonstrates real-world server configuration management with minimal manual intervention.

***

## Suggested badge block

If you want a more polished GitHub look, add this near the top:

```md
![AWS](https://img.shields.io/badge/AWS-EC2-orange)
![Ansible](https://img.shields.io/badge/Ansible-Automation-red)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420)
![Nginx](https://img.shields.io/badge/Nginx-Web%20Server-brightgreen)
```


## Short repo description

> AWS EC2-based configuration management project using Ansible to automatically install and manage Nginx on a remote Ubuntu server.

## If you want it more attractive

I can rewrite this into a more premium GitHub README style with:

- a strong hero section,
- badges,
- project screenshots section,
- architecture diagram,
- setup steps,
- results,
- and a cleaner visual layout.
