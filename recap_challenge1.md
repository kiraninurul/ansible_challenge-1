# Inventory
[webservers]
pod-kiraninrl-managed1 ansible_host=10.10.10.12 ansible_user=student

# ansible.cfg
[defaults]
inventory = inventory
remote_user = student
host_key_checking = False

# laravel.yaml
---
- name: Deploy Laravel Ecommerce on Apache
  hosts: webservers
  become: yes
  vars:
    ansible_python_interpreter: /usr/bin/python3
    project_path: /var/www/html/laravel-ecommerce
    db_name: beyond
    db_user: tesla
    db_pass: tesla

  environment:
    ANSIBLE_DEPRECATION_WARNINGS: "False"
    ANSIBLE_LOCAL_TEMP: "/tmp"

  tasks:
    - name: 1.1 Add Ondrej PHP PPA
      apt_repository:
        repo: 'ppa:ondrej/php'
        state: present
        update_cache: yes

    - name: 1.2 Install Required Packages
      apt:
        name:
          - apache2
          - mysql-server
          - git
          - npm
          - php8.1
          - php8.1-xml
          - php8.1-mysql
          - php8.1-mbstring
          - php8.1-zip
          - php8.1-curl
          - php8.1-gd
          - libapache2-mod-php8.1
          - python3-pymysql
        state: present

    - name: 2. Install Composer Globally
      get_url:
        url: https://getcomposer.org/installer
        dest: /tmp/composer-setup.php

    - name: Run Composer Installer
      command: php /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer
      args:
        creates: /usr/local/bin/composer

    - name: 3. Git Clone Laravel Source Code
      ansible.builtin.git:
        repo: https://github.com/kunal254/laravel-8-ecommerce.git
        dest: "{{ project_path }}"
        force: true

    - name: 4.0 Set Directory Permissions for Composer
      file:
        path: "{{ project_path }}"
        owner: student
        group: www-data
        mode: '0775'
        recurse: yes

    - name: 4.1 Install Laravel Dependencies via Composer
      community.general.composer:
        command: update
        working_dir: "{{ project_path }}"
      become: yes
      become_user: student  # Menjalankan sebagai user biasa agar tidak error root

    - name: 4.2 Copy .env file
      copy:
        src: "{{ project_path }}/.env.example"
        dest: "{{ project_path }}/.env"
        remote_src: yes

    - name: 4.3 Set Final Permissions for Storage and Cache
      file:
        path: "{{ item }}"
        owner: www-data
        group: www-data
        mode: '0775'
        recurse: yes
      with_items:
        - "{{ project_path }}/storage"
        - "{{ project_path }}/bootstrap/cache"

    - name: 4.4 Generate App Key
      command: php artisan key:generate
      args:
        chdir: "{{ project_path }}"

    - name: 4.5 Generate Symbolic Link
      command: php artisan storage:link
      args:
        chdir: "{{ project_path }}"

    - name: 4.6.1 Install MySQL
      apt:
        name: mysql-server
        state: present

    - name: 4.6.2 Ensure MySQL is Started
      systemd:
        name: mysql
        state: started
        enabled: yes

    - name: 4.6.3 Wait for MySQL Port
      wait_for:
        port: 3306
        timeout: 30

    - name: 4.6.4 Configure MySQL Database
      mysql_db:
        name: "{{ db_name }}"
        state: present
        login_unix_socket: /var/run/mysqld/mysqld.sock

    - name: 4.6.5 Configure MySQL User
      mysql_user:
        name: "{{ db_user }}"
        password: "{{ db_pass }}"
        priv: "{{ db_name }}.*:ALL"
        state: present
        login_unix_socket: /var/run/mysqld/mysqld.sock

    - name: 4.7 Update .env with DB Credentials
      lineinfile:
        path: "{{ project_path }}/.env"
        regexp: "{{ item.regexp }}"
        line: "{{ item.line }}"
      with_items:
        - { regexp: '^DB_DATABASE=', line: 'DB_DATABASE={{ db_name }}' }
        - { regexp: '^DB_USERNAME=', line: 'DB_USERNAME={{ db_user }}' }
        - { regexp: '^DB_PASSWORD=', line: 'DB_PASSWORD={{ db_pass }}' }
        - { regexp: '^DB_HOST=', line: 'DB_HOST=127.0.0.1' }

    - name: 4.8 Run Migrations and Seeders (Fresh Install)
      command: php artisan migrate:fresh --seed --force
      args:
        chdir: "{{ project_path }}"

    - name: 5. Configure Apache VirtualHost
      copy:
        content: |
          <VirtualHost *:80>
              DocumentRoot {{ project_path }}/public
              <Directory {{ project_path }}/public>
                  AllowOverride All
                  Require all granted
              </Directory>
          </VirtualHost>
        dest: /etc/apache2/sites-available/laravel.conf

    - name: 5.1 Enable Laravel Site
      command: "{{ item }}"
      with_items:
        - a2ensite laravel.conf
        - a2dissite 000-default.conf
        - a2enmod rewrite

    - name: 6. Final Restart Services
      systemd:
        name: "{{ item }}"
        state: restarted
      with_items:
        - apache2
        - mysq
