# Ansible App Deployment

This repository contains an Ansible playbook to simplify application deployment on multiple Linux servers.

## Inputs

The playbook accepts as input:
- `username'
- `appname` 
- `url'

Inputs can be provided via interactive prompts or `--extra-vars`.

## What it does

1. Creates a new user 'username'
2. Downloads the package from `url`
3. Extracts the package into `/home/<username>/<appname>/`
4. Starts `<appname>.sh` in the background using a systemd service

## Requirements

- Ansible installed on your local machine
- SSH access to your target servers
- After extraction, the script exists at: `/home/<username>/<appname>/<appname>.sh`

## Inventory

Edit `inventory/hosts.ini` to add hosts and set `ansible_user`.

## Run

Interactive prompts:

```bash
ansible-playbook playbook.yml -i inventory/hosts.ini
```

Non-interactive:

```bash
ansible-playbook playbook.yml \
  -i inventory/hosts.ini \
  -e "username=appuser appname=myapp url=https://example.com/myapp.tar.gz"
```