**Welcome to the Ansible-Notes wiki!**

******Install Ansible**********

sudo apt-add-repository -y ppa:ansible/ansible
sudo apt-get update
sudo apt-get install -y ansible

vi /etc/ansible/hosts
[web]
192.168.22.10
192.168.22.11
[local]
127.0.0.1
**Basic: Running Commands**

$ ansible all -m ping
127.0.0.1 | success >> {
    "changed": false,
    "ping": "pong"
}

ansible all -m ping -s -k -u vagrant
all - Use all defined servers from the inventory file
-m ping - Use the "ping" module, which simply runs the ping command and returns the results
-s - Use "sudo" to run the commands
-k - Ask for a password rather than use key-based authentication
-u vagrant - Log into servers using user vagrant

Modules
Ansible uses "modules" to accomplish most of its Tasks. Modules can do things like install software, copy files, use templates and much more.

ansible all -s -m shell -a 'apt-get install nginx'
Here, the sudo apt-get install nginx command will be run using the "shell" module. The -a flag is used to pass any arguments to the module. I use -s to run this command using sudo

ansible all -s -m apt -a 'pkg=nginx state=installed update_cache=true'
127.0.0.1 | success >> {
    "changed": false
}
This will use the apt module to update the repository cache and install Nginx (if not installed).

Going over the command:

all - Run on all defined hosts from the inventory file
-s - Run using sudo
-m apt - Use the apt module
-a 'pkg=nginx state=installed update_cache=true' - Provide the arguments for the apt module, including the package name, our desired end state and whether to update the package repository cache or not

Basic Playbook
Create file nginx.yml:
---
- hosts: local
  tasks:
   - name: Install Nginx
     apt: pkg=nginx state=installed update_cache=true

This Task does exactly the same as our ad-hoc command, however I chose to specify my "local" group of servers rather than "all". We can run it with the ansible-playbook command:

$ ansible-playbook -s nginx.yml
Use use -s to tell Ansible to use sudo again, and then pass the Playbook file.

**Handlers**