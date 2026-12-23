# Ansible playbooks for refreshing Atlassian DEV/INT environments

Copies Jira and Confluence instances from PROD to DEV or INT: takes a snapshot in PROD, transfers the archives, restores the application and database, then adjusts plugins, base URL, application links and banner.

> All names in `inventories/example` are placeholders. Real host names, customer names and vaults do **not** belong in this repository.

## Status

The project is no longer in active development.

| Application | State |
| --- | --- |
| Jira | Full workflow implemented and tested |
| Confluence | Partial: snapshot and file deployment only. Database restore, service stop/start and base URL are not implemented yet |

## Requirements

* Linux, macOS or WSL with Python 3
* SSH access to the target systems
* `rsync` and `psql` / `pg_restore` on the target systems, `pg_dump` in PROD

```bash
python3 -m venv ansible_env
source ansible_env/bin/activate
pip install ansible
ansible-galaxy collection install -r requirements.yml
```

## Create your inventory

`inventories/*` is ignored by Git; only `inventories/example` is versioned.

```bash
cp -r inventories/example inventories/local
```

| Path | Content |
| --- | --- |
| `hosts.yml` | Hosts. PROD is `<name>`, the targets are `<name>-dev` and `<name>-int` |
| `group_vars/all/` | Shared paths, plugins, application links |
| `group_vars/{dev,int,prod}.yml` | Value of `env` |
| `group_vars/{jira,confluence}.yml` | `app` and `ENV_USER` |
| `host_vars/<host>.yml` | Instance, database, service, URLs |
| `vault/<dev\|int\|production>/<name>.yml` | Passwords, encrypted |

Group names are global in Ansible. Per-environment groups therefore need a suffix (`jira_dev`, `jira_int`, `jira_prod`); otherwise `dev` would also contain PROD hosts.

Each instance needs one vault per environment (`production` and the target). Template: `vault/example.yml`.

```bash
mkdir -p inventories/local/vault/int
cp inventories/local/vault/example.yml inventories/local/vault/int/demo-jira.yml
ansible-vault encrypt inventories/local/vault/int/demo-jira.yml
```

The default location is `inventories/local/vault`. If your vaults are stored elsewhere, pass `-e vault_dir=/path/to/vault`.

## Usage

The private SSH key for the transfer from PROD is read from an environment variable:

```bash
export DEPLOY_SSH_PRIVATE_KEY="$(cat ~/.ssh/id_deploy)"
```

```bash
ansible-playbook restore_to_dev_int.yml -i inventories/local/hosts.yml -e target_host=demo-jira -e env=int --ask-vault-pass
```

| Variable | Meaning |
| --- | --- |
| `target_host` | Name of the PROD instance in the inventory |
| `env` | Target: `dev` or `int` |
| `INCLUDE_ATTACHMENTS` | Transfer attachments (default: `false`) |
| `REMOVE_BACKUPS` | Delete configuration backups afterwards (default: `false`) |

The playbook deletes the target instance and clears its database. It aborts if the target database is the PROD database.

## Check the inventory

```bash
ansible-inventory -i inventories/local/hosts.yml --graph
```
