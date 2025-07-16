Welcome to the ansible wiki!

Key Concepts
To organize your fractured knowledge, here's a breakdown of Ansible's building blocks:docs.ansible.comdocs.ansible.com

Inventory: A file listing managed nodes (hosts) and grouping them logically (e.g., by role like "webservers" or location like "datacenter"). It can include variables for customization.
Playbooks: YAML files defining automation workflows. A playbook contains "plays" (sets of instructions for specific hosts) and "tasks" (actions using modules).
Modules: Reusable code units that perform specific actions (e.g., ansible.builtin.ping to test connectivity or ansible.builtin.yum for package management). There are thousands available.
Roles: Bundles of playbooks, tasks, variables, and files for reusable, organized code (e.g., a "webserver" role to install and configure Apache).
Variables: Values stored and reused across playbooks (e.g., http_port: 80). Can be defined in inventory, playbooks, or external files.
Facts: Automatically gathered info about managed nodes (e.g., OS version, IP address) via the setup module, used in conditional logic.
These concepts interconnect: Inventories define "what" to target, playbooks define "how" using modules and variables, and facts/roles add intelligence and reusability.

Getting Started Step-by-Step
Let's build from basics. Assume you have Ansible installed and SSH access to some test machines (e.g., VMs).

Build an Inventory:
Create inventory.ini (INI format for simplicity):
text

Collapse

Wrap

Copy
[myhosts]
192.0.2.50
192.0.2.51
Or in YAML (inventory.yaml):
text

Collapse

Wrap

Copy
myhosts:
  hosts:
    host1:
      ansible_host: 192.0.2.50
Group logically: Add sections like [webservers] or use children for metagroups.
Add variables: e.g., ansible_user: myuser under a group.
Verify: ansible-inventory -i inventory.ini --list
Test connectivity: ansible myhosts -i inventory.ini -m pingdocs.ansible.com
Create and Run a Playbook:
Create playbook.yaml:
text

Collapse

Wrap

Copy
- name: Basic Play
  hosts: myhosts
  tasks:
    - name: Ping hosts
      ansible.builtin.ping:
    - name: Print message
      ansible.builtin.debug:
        msg: Hello from Ansible!
Run: ansible-playbook -i inventory.ini playbook.yaml
Output shows gathering facts, task results, and a recap (e.g., "ok=3" means success).docs.ansible.com
Use Ad-Hoc Commands (for quick tasks without playbooks):
Format: ansible [hosts] -m [module] -a "[args]"
Examples:
Reboot: ansible myhosts -a "/sbin/reboot" -become
Install package: ansible webservers -m ansible.builtin.apt -a "name=nginx state=present" -become
Copy file: ansible myhosts -m ansible.builtin.copy -a "src=/local/file dest=/remote/file"
Gather facts: ansible all -m ansible.builtin.setup
Use --check for dry runs or -f 10 for parallel execution.docs.ansible.com
Practice these on a local Vagrant setup or cloud VMs to solidify.

Best Practices
To avoid common pitfalls:docs.ansible.com

Use version control (e.g., Git) for all files.
Name everything descriptively (plays, tasks).
Use fully qualified collection names (e.g., ansible.builtin.copy).
Separate environments (prod/staging inventories).
Encrypt secrets with Ansible Vault.
Test in staging; use --syntax-check and serial for rolling updates.
Keep it simple: Whitespace, comments, and dynamic inventories for clouds.
Advanced Topics Overview
Once comfortable, explore:docs.ansible.com

Unsafe Strings: Mark data with !unsafe to prevent unwanted templating (e.g., for passwords with special chars).
YAML Anchors/Aliases: Reuse values efficiently, like &anchor and *alias for shared configs.
Dive into loops, conditionals, handlers (for notifications), and roles for modular code.
Collections for extending functionality.
Further Resources
Official docs for depth.docs.ansible.com
Hands-on tutorial with web server setup.betterstack.com
Beginner examples and playbooks.spacelift.io
Practice by automating a simple task like setting up a LAMP stack. If stuck, share specifics!




16 web pages







I don't need to install anything. explain and elaborate on the key concepts. use numerous examples. talk about file/folder structure if need be




Thought for 80s
Key Concepts in Ansible
Ansible's core revolves around a few fundamental concepts that work together to enable automation. These include inventory (defining what systems to manage), playbooks (orchestrating how to manage them), modules (the building blocks for actions), roles (organizing reusable code), variables (customizing behavior), and facts (gathering system information). I'll explain each in detail, elaborate on their purpose and usage, and provide numerous examples drawn from Ansible's documentation and best practices. These concepts are interconnected—for instance, playbooks reference inventory hosts, use modules in tasks, incorporate roles, and leverage variables and facts for dynamic execution.

Inventory

The inventory is essentially Ansible's address book: a list of managed nodes (hosts) that Ansible targets for automation. It defines the "what" and "where" of your operations, allowing you to group hosts logically (e.g., by function, location, or environment) and attach variables to them for customization. Inventories can be static files or dynamically generated via scripts or plugins (e.g., for cloud environments like AWS or OpenStack). This makes Ansible scalable—you can manage a few local VMs or thousands of servers across data centers without installing agents on them.

Elaboration: Inventories support multiple formats, primarily INI (simple key-value style) and YAML (more structured and hierarchical). Groups help in targeting subsets of hosts; for example, you might have a "webservers" group for frontend machines and "dbservers" for databases. Hosts can belong to multiple groups, and you can create parent-child relationships (e.g., "prod" as a parent group containing "east" and "west" child groups). Default groups like "all" (every host) and "ungrouped" (hosts not in other groups) are always present. You can add ranges for efficiency (e.g., numbering servers sequentially) and combine multiple inventory sources (e.g., separate files for staging and production). This structure prevents repetition and enables precise targeting in playbooks or ad-hoc commands.docs.ansible.com

Examples:

Basic INI Inventory: A simple file listing ungrouped hosts and groups.
text

Collapse

Wrap

Copy
mail.example.com

[webservers]
foo.example.com
bar.example.com

[dbservers]
one.example.com
two.example.com
three.example.com
Here, running ansible webservers -m ping would test connectivity only to foo and bar.
YAML Inventory with Groups and Variables: More readable for complex setups, including host-specific vars.
text

Collapse

Wrap

Copy
all:
  children:
    webservers:
      hosts:
        foo.example.com:
          ansible_user: deployer
          http_port: 80
        bar.example.com:
    dbservers:
      hosts:
        one.example.com:
        two.example.com:
        three.example.com:
The variable http_port could be used in a playbook to configure Apache on foo.example.com.
Host Ranges in INI: For large fleets.
text

Collapse

Wrap

Copy
[webservers]
www[01:50].example.com
This targets www01.example.com through www50.example.com. Add a stride like [01:50:2] for every other host (odd numbers).
Parent-Child Groups in YAML: For hierarchical organization.
text

Collapse

Wrap

Copy
prod:
  children:
    east:
      hosts:
        foo.example.com:
        one.example.com:
    west:
      hosts:
        bar.example.com:
        three.example.com:
Targeting "prod" would include all hosts in east and west.
Multiple Sources: Run ansible-playbook site.yml -i staging_inventory -i prod_inventory to combine staging and production inventories dynamically.
Playbooks

Playbooks are the "recipes" of Ansible: YAML files that define a series of plays, each mapping a set of hosts to tasks. They describe the desired state of systems declaratively (what should be, not how to do it step-by-step), making them idempotent—running them multiple times won't cause harm if the state is already achieved. Playbooks orchestrate multi-machine workflows, handle errors, and support features like privilege escalation or check mode for dry runs.

Elaboration: A playbook starts with a list of plays, each specifying hosts (from inventory), remote user, and tasks (which call modules). Tasks run sequentially per play, but you can parallelize across hosts with forks. Plays can include conditionals, loops, handlers (for notifications like restarting services on change), and imports. They're great for complex deployments, like rolling updates where you update web servers before databases. Use ansible-playbook to execute them, with options like --check for simulation or --diff to show changes.docs.ansible.com

Examples:

Simple Playbook with Two Plays: Updates web and DB servers.
text

Collapse

Wrap

Copy
---
- name: Update web servers
  hosts: webservers
  remote_user: root
  tasks:
    - name: Ensure apache is latest
      ansible.builtin.yum:
        name: httpd
        state: latest
    - name: Write apache config
      ansible.builtin.template:
        src: /srv/httpd.j2
        dest: /etc/httpd.conf

- name: Update db servers
  hosts: databases
  remote_user: root
  tasks:
    - name: Ensure postgresql is latest
      ansible.builtin.yum:
        name: postgresql
        state: latest
    - name: Start postgresql
      ansible.builtin.service:
        name: postgresql
        state: started
Run with ansible-playbook update_servers.yml.
Playbook with Conditionals: Installs packages based on OS family (using facts).
text

Collapse

Wrap

Copy
---
- name: Install web server
  hosts: webservers
  tasks:
    - name: Install Apache on RedHat
      ansible.builtin.yum:
        name: httpd
        state: present
      when: ansible_facts['os_family'] == 'RedHat'
    - name: Install Apache on Debian
      ansible.builtin.apt:
        name: apache2
        state: present
      when: ansible_facts['os_family'] == 'Debian'
Playbook with Handlers: Restarts service only if config changes.
text

Collapse

Wrap

Copy
---
- name: Configure app
  hosts: app_servers
  tasks:
    - name: Copy config
      ansible.builtin.template:
        src: app.conf.j2
        dest: /etc/app.conf
      notify: Restart app service
  handlers:
    - name: Restart app service
      ansible.builtin.service:
        name: myapp
        state: restarted
Loop in Playbook: Install multiple packages.
text

Collapse

Wrap

Copy
---
- name: Install tools
  hosts: all
  tasks:
    - name: Install packages
      ansible.builtin.package:
        name: "{{ item }}"
        state: present
      loop:
        - git
        - vim
        - curl
Asynchronous Task: For long-running operations.
text

Collapse

Wrap

Copy
---
- name: Run long task
  hosts: databases
  tasks:
    - name: Simulate long task
      ansible.builtin.command: sleep 30
      async: 45
      poll: 0
Modules

Modules are the "tools" in Ansible's toolbox: reusable scripts that perform specific actions, like managing files, installing packages, or querying cloud APIs. They're idempotent by design, checking if a change is needed before acting. Modules can be used in ad-hoc commands (for quick one-offs) or playbooks (for structured workflows). There are thousands available in collections like ansible.builtin, and you can write custom ones.

Elaboration: In ad-hoc mode, use ansible [hosts] -m [module] -a "args". In playbooks, modules appear in tasks. Common categories include system (e.g., user, service), file (e.g., copy, template), package (e.g., apt, yum), and cloud (e.g., aws_s3). Arguments are key=value pairs, and many support check mode. Modules return JSON data, which can be registered as variables.docs.ansible.com

Examples:

Ad-Hoc with Command Module: Run a shell command. ansible atlanta -a "/sbin/reboot" -become (Reboots all hosts in atlanta group with sudo.)
Ad-Hoc with Copy Module: Transfer file. ansible webservers -m ansible.builtin.copy -a "src=/etc/hosts dest=/tmp/hosts"
Ad-Hoc with File Module: Create directory. ansible webservers -m ansible.builtin.file -a "dest=/path/to/dir mode=755 state=directory"
Ad-Hoc with Yum Module: Install package. ansible webservers -m ansible.builtin.yum -a "name=nginx state=latest"
Ad-Hoc with User Module: Add user. ansible all -m ansible.builtin.user -a "name=foo password=<encrypted>"
Ad-Hoc with Service Module: Restart service. ansible webservers -m ansible.builtin.service -a "name=httpd state=restarted"
Playbook Task with Template Module: Deploy config from Jinja2 template.
text

Collapse

Wrap

Copy
- name: Deploy config
  ansible.builtin.template:
    src: myconfig.j2
    dest: /etc/myconfig.conf
Playbook Task with Setup Module: Gather facts explicitly. ansible all -m ansible.builtin.setup
Custom Module Example: If you create a module "hello.py" in library/, use it as ansible all -m hello.
Roles

Roles bundle related tasks, variables, files, templates, and handlers into a reusable package with a standard directory structure. They're like pre-packaged playbooks for common setups (e.g., "install Nginx"), promoting modularity and sharing via Ansible Galaxy.

Elaboration: Roles are included in playbooks via the roles: keyword or include_role module. Dependencies allow one role to require others (e.g., "webapp" depends on "database"). The structure ensures separation: tasks/main.yml for actions, defaults/main.yml for overridable vars, etc. This makes code DRY (Don't Repeat Yourself) and easier to maintain.docs.ansible.com

Examples:

Basic Role Structure:
text

Collapse

Wrap

Copy
roles/
  common/
    defaults/
      main.yml  # e.g., http_port: 80
    files/
      script.sh
    handlers/
      main.yml  # e.g., restart apache
    meta/
      main.yml  # dependencies
    tasks/
      main.yml  # install tasks
    templates/
      config.j2
    vars/
      main.yml  # fixed vars
Including Roles in Playbook:
text

Collapse

Wrap

Copy
---
- hosts: webservers
  roles:
    - common
    - apache
Applies "common" then "apache" role to webservers.
Platform-Specific Tasks in Role: In roles/web/tasks/main.yml:
text

Collapse

Wrap

Copy
- import_tasks: redhat.yml
  when: ansible_facts['os_family']|lower == 'redhat'
- import_tasks: debian.yml
  when: ansible_facts['os_family']|lower == 'debian'
redhat.yml: Use yum to install httpd.
Role with Dependencies: In roles/myapp/meta/main.yml:
text

Collapse

Wrap

Copy
dependencies:
  - role: common
    vars:
      some_var: 3
  - role: apache
    vars:
      port: 80
Dynamic Include:
text

Collapse

Wrap

Copy
- include_role:
    name: example
  when: condition_met
Variables

Variables store reusable values to parameterize playbooks, making them flexible across environments. They can be simple scalars, lists, dictionaries, or booleans, defined in various places (inventory, playbooks, roles, CLI) with precedence rules (e.g., CLI overrides inventory).

Elaboration: Use Jinja2 syntax {{ var_name }} to reference them. Booleans accept values like 'yes'/true/1. Lists and dicts support merging. Register variables from task outputs for dynamic use. Avoid invalid names (e.g., no hyphens). Variables enable conditionals and templates.docs.ansible.com

Examples:

Simple Variable in Playbook:
text

Collapse

Wrap

Copy
remote_path: /opt/app
Use: dest: '{{ remote_path }}/config'
Boolean Variable:
text

Collapse

Wrap

Copy
enable_feature: yes
Or 'true', 'on', etc.
List Variable:
text

Collapse

Wrap

Copy
regions:
  - northeast
  - southeast
Reference: {{ regions[0] }} → 'northeast'
Dictionary Variable:
text

Collapse

Wrap

Copy
user:
  name: alice
  age: 30
Reference: {{ user.name }} or {{ user['name'] }}
Merging Lists:
text

Collapse

Wrap

Copy
- set_fact:
    merged: "{{ list1 + list2 }}"
Merging Dictionaries:
text

Collapse

Wrap

Copy
- set_fact:
    merged: "{{ dict1 | combine(dict2) }}"
Registered Variable:
text

Collapse

Wrap

Copy
- shell: /usr/bin/foo
  register: result
- debug:
    msg: "{{ result.stdout }}"
  when: result.rc == 0
CLI Override: ansible-playbook site.yml -e "http_port=8080"
Facts

Facts are system details gathered automatically by Ansible (via the setup module) about managed nodes, like OS, IP, memory, or hardware. They're stored as variables under ansible_facts and used for conditional logic or templating.

Elaboration: Facts enable adaptive playbooks (e.g., install apt on Debian, yum on RedHat). Gathering happens at playbook start but can be disabled with gather_facts: false for speed, or run manually. Custom facts can be added via scripts in /etc/ansible/facts.d.docs.ansible.comdocs.ansible.com

Examples:

Reference Fact: {{ ansible_facts['os_family'] }} → 'Debian' or 'RedHat'
Conditional on Fact:
text

Collapse

Wrap

Copy
when: ansible_facts['distribution'] == 'Ubuntu'
Nested Fact: {{ ansible_facts['eth0']['ipv4']['address'] }} → IP address
Gather Manually: ansible all -m setup -a 'filter=ansible_os_family'
Custom Fact Script: A .fact file returning JSON, e.g., {"custom_var": "value"}, accessible as {{ ansible_local.custom_var }}
File/Folder Structure Best Practices
A well-organized project structure is crucial for scalability, collaboration, and maintainability in Ansible. Avoid monolithic files; instead, separate concerns like inventory, playbooks, roles, and variables. Use version control (e.g., Git) for everything.

Elaboration: Start with a top-level directory for your project. Place inventories in a dedicated folder or file. Group_vars and host_vars directories hold variables tied to groups/hosts. Roles go in a roles/ subdir for reusability. Playbooks at the root or in playbooks/. Include ansible.cfg for config overrides. For large projects, use environments (e.g., prod/, staging/) with separate inventories. Tools like ansible-galaxy can init roles with standard structure.docs.ansible.com+3 more

Example Structure:

text

Collapse

Wrap

Copy
ansible-project/
  ansible.cfg          # Config like inventory path, roles_path
  inventories/
    production/        # Dir for prod inventory
      hosts.yml        # YAML inventory
      group_vars/
        all.yml        # Vars for all groups
        webservers.yml # Group-specific vars
      host_vars/
        foo.yml        # Host-specific vars
    staging/           # Similar for staging
  playbooks/
    site.yml           # Main playbook
    deploy_web.yml     # Sub-playbook
  roles/
    common/            # Role dir
      defaults/
        main.yml
      tasks/
        main.yml
      ... (other role subdirs)
    apache/
      ... 
  files/               # Global files for copy module
  templates/           # Global templates
  vars/                # Additional vars files
  library/             # Custom modules
  requirements.yml     # For ansible-galaxy dependencies
Run with ansible-playbook -i inventories/production playbooks/site.yml.
For secrets, use ansible-vault in group_vars/host_vars.
In teams, keep host_vars/group_vars with inventory for logical grouping.