## 1. What is Ansible ?
Ansible is an open-source automation tool used to automate server configuration, application deployment, and task automation.

## 2. What is the difference between Ansible and Puppet/Chef ?
Ansible is agentless, while Puppet and Chef require agents installed on managed nodes. Ansible uses SSH for communication, whereas Puppet and Chef use their own agents.

## 3. What is an Ansible playbook ?
Ansible playbook is YAML file that contain set of instruction (Tasks) to be executed on remote hosts. It describes the desire state of the system.

## 4. How do you install Ansible ?
sudo yum install epel-release -y # Enable the EPEL repository </br>
sudo apt-get install ansible # For Ubuntu/Debian. </br>
sudo yum install ansible     # For Centos/RHEL

## 5. What is an Ansible role ?
An ansible role is collection of tasks, variables, files, and templates organised in predefined structure to simplify the management of configurations and applications.

## 6. How do run ansible playbook?
ansible-playbook <playbook_file.yml>

## 7. What is an Ansible Inventory ?
Ansible inventory is file or a location where we store managed node details such as hostname, and IP addresses.
