## **1) Automatiser la création des utilisateurs, paramètres de compte et boîtes mail**

-Terraform peut être utilisé pour provisionner des utilisateurs dans le cloud (AWS IAM, Azure AD, GCP IAM, etc.).

-Ansible peut gérer la création d’utilisateurs sur des serveurs Linux et configurer leurs paramètres.

-Si vous utilisez Microsoft 365 ou G Suite, vous pouvez intégrer Ansible avec des modules dédiés (community.microsoft pour Microsoft 365).

Exemple : 

``` yml
- name: Create users and configure accounts
  hosts: all
  become: yes
  vars:
    users:
      - username: "john.doe"
        password: "SuperSecret123"
      - username: "jane.smith"
        password: "AnotherSecret456"
  tasks:
    - name: Create users
      user:
        name: "{{ item.username }}"
        password: "{{ item.password | password_hash('sha512') }}"
        shell: "/bin/bash"
        state: present
      with_items: "{{ users }}"

    - name: Create mail directory
      file:
        path: "/home/{{ item.username }}/Maildir"
        state: directory
        owner: "{{ item.username }}"
        group: "{{ item.username }}"
        mode: '0700'
      with_items: "{{ users }}"
```
Exécution:

`ansible-playbook -i inventory.ini playbook-users.yml`

## **2️) Vérifier la charge CPU et l’occupation des espaces disques**

-Ansible peut être utilisé pour exécuter des tâches de monitoring simple en SSH.

-Vous pouvez intégrer des outils comme Prometheus + Grafana pour une surveillance avancée.

Exemple:

``` yml
- name: Check CPU and Disk Usage
  hosts: all
  become: yes
  tasks:
    - name: Get CPU usage
      shell: "top -bn1 | grep 'Cpu'"
      register: cpu_usage

    - name: Get disk usage
      shell: "df -h"
      register: disk_usage

    - debug:
        msg: 
          - "CPU Usage: {{ cpu_usage.stdout }}"
          - "Disk Usage: {{ disk_usage.stdout }}"
```
Exécution:

`ansible-playbook -i inventory.ini playbook-monitoring.yml`


## **3)Rechercher les logs pour savoir où un utilisateur s'est connecté**

-Ansible peut exécuter des commandes comme last ou journalctl sur plusieurs machines.

-Pour une solution plus complète, ELK (Elasticsearch, Logstash, Kibana) ou Graylog sont recommandés.

Exemple:

```yml
- name: Check user login history
  hosts: all
  become: yes
  vars:
    user: "john.doe"
  tasks:
    - name: Find login history
      shell: "last | grep {{ user }}"
      register: login_info
      ignore_errors: yes

    - name: Find SSH login attempts
      shell: "journalctl -u sshd | grep {{ user }}"
      register: ssh_logins
      ignore_errors: yes

    - debug:
        msg: 
          - "Login History: {{ login_info.stdout }}"
          - "SSH Logins: {{ ssh_logins.stdout }}"
```
Exécution:

`ansible-playbook -i inventory.ini playbook-user-login.yml`

## **4️) Automatiser la mise en place de services via des outils DevOps**

-Terraform peut provisionner des serveurs (EC2, VM Azure, GCP Compute Engine).

-Ansible peut configurer les services (Nginx, PostgreSQL, Docker, Kubernetes, etc.).

Exemple:

```yml
- name: Install and start Nginx
  hosts: all
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```
Exécution:

`ansible-playbook -i inventory.ini playbook-nginx.yml`