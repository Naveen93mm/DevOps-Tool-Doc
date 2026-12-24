# Ansible — Practical Training Guide

> Ansible configures many servers from one machine using SSH. Run the commands **one by one, in order**.

## Lab Setup
- **Control node:** the machine where Ansible is installed.
- **Managed nodes:** the servers Ansible configures. All use Ubuntu.
- Allow SSH (22) from the control node, and HTTP (80) from your IP.


## 1. Installation (control node only)

```bash
sudo apt update
```
Updates the package list.

```bash
sudo apt install ansible -y
```
Installs Ansible.

```bash
ansible --version
```
Confirms the installation.

```bash
mkdir -p ~/ansible-lab
```
Creates a lab folder.

```bash
cd ~/ansible-lab
```
Moves into it. Copy your `key.pem` into this folder.

```bash
chmod 400 key.pem
```
Protects the key, which SSH requires.


## 2. Inventory

The **inventory** is the list of servers Ansible manages. Our inventory file is named `hosts`.

### 2.1 Single Machine
Use this when you have only one server.

```bash
nano hosts
```
Creates the inventory. Use your server's private IP.

Type this inside nano (use spaces, not tabs):
```ini
m1 ansible_host=172.31.9.204 ansible_user=ubuntu ansible_ssh_private_key_file=key.pem
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

- `m1`: a short name for the server
- `ansible_host`: its IP address
- `ansible_user`: the login user
- `ansible_ssh_private_key_file`: the key used to log in

```bash
ansible m1 -m ping -i hosts
```
Tests the connection. Type `yes` if asked. A successful reply shows `pong`.

### 2.2 Group of Machines
Put servers under a group name, so one command runs on all of them.

```bash
nano hosts
```
Edits the inventory. `[web]` is the group name.

Type this inside nano (use spaces, not tabs):
```ini
[web]
m1 ansible_host=172.31.9.204 ansible_user=ubuntu ansible_ssh_private_key_file=key.pem
m2 ansible_host=172.31.9.205 ansible_user=ubuntu ansible_ssh_private_key_file=key.pem
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
ANSIBLE_HOST_KEY_CHECKING=False ansible web -m ping -i hosts
```
Tests the whole group and skips the `yes` prompt (lab use only).


## 3. Ad-hoc Commands

Ad-hoc commands are quick one-line tasks, without writing a playbook.

```bash
ansible all -m ping -i "127.0.0.1," -c local
```
Tests Ansible on the control node itself.

```bash
ansible all -m ping -i hosts
```
Pings every server in the inventory.

```bash
ansible web -i hosts -m command -a "touch dev.txt"
```
`command` runs one simple command.

```bash
ansible web -i hosts -m shell -a "mkdir -p devops && cd devops && touch demo.yml"
```
`shell` also supports `&&` and pipes.


## 4. Playbook

A **playbook** is a YAML file that lists tasks to run on servers.

```bash
nano nginx.yml
```
Creates the playbook. `become: yes` means run with sudo.

Type this inside nano (use spaces, not tabs):
```yaml
---
- name: Install and start Nginx
  hosts: all
  become: yes
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Start and enable nginx
      service:
        name: nginx
        state: started
        enabled: yes
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
ansible-playbook -i hosts nginx.yml
```
Runs the playbook.


## 5. Variables

A variable stores a value once, so you can reuse and change it easily.

```bash
nano var.yml
```
Creates the playbook.

Type this inside nano (use spaces, not tabs):
```yaml
---
- name: Install package using a variable
  hosts: all
  become: yes
  vars:
    package_name: nginx
  tasks:
    - name: Print the variable
      debug:
        msg: "Package name is {{ package_name }}"

    - name: Install the package
      apt:
        name: "{{ package_name }}"
        state: present
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
ansible-playbook -i hosts var.yml
```
Runs the playbook.


## 6. Loops

A loop repeats one task for many items.

```bash
nano lop.yml
```
Creates the playbook. `item` is the current value in the loop.

Type this inside nano (use spaces, not tabs):
```yaml
---
- name: Install multiple packages
  hosts: all
  become: yes
  tasks:
    - name: Install packages
      apt:
        name: "{{ item }}"
        state: present
      loop:
        - git
        - curl
        - vim
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
ansible-playbook -i hosts lop.yml
```
Runs the playbook.


## 7. Conditions (if / else)

`when` runs a task only if a condition is true. Ansible has no `else` keyword, so we write **two tasks with opposite conditions**.

- **If** the server is Ubuntu, install `apache2`.
- **Else**, install `httpd`.

```bash
ansible all -i hosts -b -m service -a "name=nginx state=stopped"
```
Stops nginx first, because Apache also uses port 80.

```bash
nano con.yml
```
Creates the playbook.

Type this inside nano (use spaces, not tabs):
```yaml
---
- name: Install a web server based on the OS
  hosts: all
  become: yes
  tasks:
    - name: IF Ubuntu, install apache2
      apt:
        name: apache2
        state: present
      when: ansible_distribution == "Ubuntu"

    - name: ELSE, install httpd
      package:
        name: httpd
        state: present
      when: ansible_distribution != "Ubuntu"
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
ansible-playbook -i hosts con.yml
```
Runs the playbook.

On Ubuntu servers, the first task runs and the second shows `skipping`.

```bash
ansible all -i hosts -b -m service -a "name=apache2 state=stopped enabled=no"
```
Stops Apache so that nginx can use port 80 again.


## 8. Project Deployment

This playbook installs nginx and deploys a website from GitHub.

```bash
nano tem.yml
```
Creates the playbook.

Type this inside nano (use spaces, not tabs):
```yaml
---
- name: Deploy project
  hosts: all
  become: yes
  vars:
    repo_url: "https://github.com/Naveen93mm/cube.git"
    deploy_path: /var/www/html
  tasks:
    - name: Install nginx and git
      apt:
        name:
          - nginx
          - git
        state: present
        update_cache: yes

    - name: Remove default index file
      file:
        path: "{{ deploy_path }}/index.html"
        state: absent

    - name: Clone GitHub repository
      git:
        repo: "{{ repo_url }}"
        dest: /tmp/cube
        version: main
        force: yes

    - name: Copy project files
      copy:
        src: /tmp/cube/
        dest: "{{ deploy_path }}/"
        remote_src: yes

    - name: Set permissions
      file:
        path: "{{ deploy_path }}"
        state: directory
        recurse: yes
        owner: www-data
        group: www-data

    - name: Restart nginx
      service:
        name: nginx
        state: restarted
        enabled: yes
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
ansible-playbook -i hosts tem.yml
```
Runs the playbook.


## 9. Handlers (Smart Restart)

A **handler** runs only when a task that notifies it makes a change. So nginx restarts only if its configuration changed.

```bash
nano h.yml
```
Creates the playbook.

Type this inside nano (use spaces, not tabs):
```yaml
---
- name: Configure nginx with a handler
  hosts: all
  become: yes
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Configure nginx
      copy:
        dest: /etc/nginx/nginx.conf
        content: |
          user www-data;
          worker_processes auto;
          pid /run/nginx.pid;

          events {
              worker_connections 1024;
          }

          http {
              include /etc/nginx/mime.types;
              server {
                  listen 80;
                  root /var/www/html;
                  index index.html;
              }
          }
      notify: Restart nginx

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
ansible-playbook -i hosts h.yml
```
Runs the playbook.


## 10. Secrets (Ansible Vault)

Vault encrypts passwords and keys, so they are not stored as plain text.

```bash
ansible-vault create secrets.yml
```
Creates an encrypted file. Set a vault password; an editor opens.

Type this in the editor, then save and exit (in nano: **Ctrl+X**, **Y**, **Enter**; in vim: press `i`, type, then **Esc** and `:wq`):
```yaml
db_user: admin
db_password: SuperSecure123
api_key: "987654321XYZ"
```

```bash
nano sec.yml
```
Creates the playbook. Do not print passwords on screen.

Type this inside nano (use spaces, not tabs):
```yaml
---
- name: Use secrets
  hosts: all
  become: yes
  vars_files:
    - secrets.yml
  tasks:
    - name: Create config file using secrets
      copy:
        dest: /tmp/app.conf
        mode: "0600"
        content: |
          DB_USER={{ db_user }}
          DB_PASSWORD={{ db_password }}

    - name: Show the user name only
      debug:
        msg: "DB user is {{ db_user }}"
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
ansible-playbook -i hosts sec.yml --ask-vault-pass
```
Runs the playbook.


## 11. Roles

A **role** is a fixed folder structure that splits a big playbook into small, reusable parts. Instead of writing everything in one file, each kind of work goes into its own folder. The same role can be used again in other projects.

```text
myproject/
├── hosts              <- inventory
├── secrets.yml        <- secret values
├── play.yml           <- main playbook: says which role to run
└── roles/
    └── myapp/         <- role name
        ├── tasks/main.yml      <- what to do
        └── handlers/main.yml   <- what to run when notified
```

Ansible automatically reads the `main.yml` file inside each folder. Below, `pro.yml` creates this structure for us.

```bash
nano pro.yml
```
Creates the generator playbook.

Type this inside nano (use spaces, not tabs):
```yaml
---
- name: Create Ansible role project structure
  hosts: localhost
  connection: local
  gather_facts: no
  tasks:
    - name: Create project directories
      file:
        path: "{{ item }}"
        state: directory
      loop:
        - myproject/roles/myapp/tasks
        - myproject/roles/myapp/handlers

    - name: Create inventory file
      copy:
        dest: myproject/hosts
        content: |
          [all]
          localhost ansible_connection=local

    - name: Create secrets file
      copy:
        dest: myproject/secrets.yml
        content: |
          db_user: admin
          db_password: MySecurePass123

    - name: Create role tasks file
      copy:
        dest: myproject/roles/myapp/tasks/main.yml
        content: |
          ---
          - name: Create config file using secrets
            copy:
              dest: /tmp/app.conf
              content: |
                DB_USER={{ '{{ db_user }}' }}
                DB_PASSWORD={{ '{{ db_password }}' }}
            notify: Show message

    - name: Create handler file
      copy:
        dest: myproject/roles/myapp/handlers/main.yml
        content: |
          ---
          - name: Show message
            debug:
              msg: "Handler executed"

    - name: Create main playbook
      copy:
        dest: myproject/play.yml
        content: |
          ---
          - name: Role example with Vault
            hosts: all
            become: yes
            vars_files:
              - secrets.yml
            roles:
              - myapp
```
Save and exit: **Ctrl+X**, then **Y**, then **Enter**.

```bash
ansible-playbook pro.yml
```
Creates the project folders and files.

```bash
cd myproject
```
Moves into the project.

```bash
ansible-vault encrypt secrets.yml
```
Encrypts the secrets file.

```bash
ansible-playbook -i hosts play.yml --ask-vault-pass
```
Runs the role.

```bash
sudo cat /tmp/app.conf
```
Shows the file created by the role.

---

### End of Lab Document
