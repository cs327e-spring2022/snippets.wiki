Follow this guide to set up your MySQL 8.0 environment for the Final Project of this course. 

**VM Creation:**
1. From the GCP console, click on Compute Engine and VM instances.
1. Click on the CREATE INSTANCE button at the top of the page.
1. In the name field, replace _instance-1_ with _mysql-final-project_. This will be the name of your instance. 
1. For the region field, choose _us-central1_ and _us-central1-a_ for the zone. 
1. Under Series, select _N1_. For the machine type, choose _n1-standard-8_.
1. In the boot disk section, change the boot disk type to _SSD persistent disk_ and _50GB_ for its size. 
1. In the Identity and API access section, make sure the service account selected is _Compute Engine default service account_. 
1. In the Access scopes field, choose _Allow full access to all Cloud APIs_. 
1. In the Firewall section, check off _Allow HTTP traffic_ and _Allow HTTPS traffic_.
1. Click the CREATE button at the bottom of the page to create your VM instance. 
1. Once your VM has been created, click on _SSH_ in the Connect field. This should bring up a new browser window with your SSH session. 

**MySQL Installation:**
1. Run the following commands in your SSH session:
1. `sudo apt update`
1. `sudo apt -y install wget`
1. `wget https://repo.mysql.com//mysql-apt-config_0.8.18-1_all.deb`
1. `sudo dpkg -i mysql-apt-config_0.8.18-1_all.deb` and choose `debian buster` if prompted to add a repository to an unsupported system.
1.  choose ok to accept the default MySQL components and product.
1. `sudo apt update`. NOTE: If this causes an error, try running `sudo apt update --allow-insecure-repositories` instead.
1. `sudo apt -y install mysql-server` and enter a root password of your choice when prompted. NOTE: If this causes an error, try running `sudo apt -y install mysql-server --allow-unauthenticated`
1.  If prompted, select ok to configure the mysql-community-server. 
1.  When prompted, select _Use Legacy Authentication Mode_. 
1.  Run `sudo systemctl status mysql` to verify your installation. 

Expected output:<br>
`sudo systemctl status mysql`<br>
`● mysql.service - MySQL Community Server`<br>
   `Loaded: loaded (/lib/systemd/system/mysql.service; enabled; vendor preset: enabled)`<br>
   `Active: active (running) since Tue 2021-11-16 01:28:35 UTC; 1min 13s ago`<br>
     `Docs: man:mysqld(8)`<br>
           `http://dev.mysql.com/doc/refman/en/using-systemd.html`<br>
  `Process: 3182 ExecStartPre=/usr/share/mysql-8.0/mysql-systemd-start pre (code=exited,`<br>
 `Main PID: 3217 (mysqld)`<br>
   `Status: "Server is operational"`<br>
    `Tasks: 37 (limit: 4915)`<br>
   `Memory: 362.9M`<br>
   `CGroup: /system.slice/mysql.service`<br>
           `└─3217 /usr/sbin/mysqld`<br>
`Nov 16 01:28:34 mysql-final-project systemd[1]: Starting MySQL Community Server...`<br>
`Nov 16 01:28:35 mysql-final-project systemd[1]: Started MySQL Community Server.`<br>

**MySQL Configuration**
1. Run `mysql -u root -p` and enter your password when prompted. 
1. Run the following commands in the mysql cli:
1. `CREATE USER 'root'@'%' IDENTIFIED BY 'your_password';` (replacing `your_password` with your actual root password)
1. `GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;`
1. `FLUSH PRIVILEGES;`
1. `SELECT host FROM mysql.user WHERE user = 'root';`

Expected output:<br>
`mysql> SELECT host FROM mysql.user WHERE user = 'root';`<br>
`+-----------+`<br>
`| host      |`<br>
`+-----------+`<br>
`| %         |`<br>
`| localhost |`<br>
`+-----------+`<br>
`2 rows in set (0.00 sec)`<br>

1. Close your ssh window and go back to the GCP console.
1. In the VM instances screen, copy the internal IP address of your VM instance. 
1. Start up your JupyterLab instance and open a terminal window
1. Open the .my.cnf file and edit the host entry by replacing the IP address with the IP address of your VM and update the password to the one you set in your ssh session.
1. Run `mysql` in the terminal to connect to your MySQL instance from your JupyterLab notebook.

Expected output:<br>
`(base) jupyter@notebook:~$ mysql`<br>
`Welcome to the MariaDB monitor.  Commands end with ; or \g.`<br>
`Your MySQL connection id is 9`<br>
`Server version: 8.0.27 MySQL Community Server - GPL`<br>

`Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.`<br>

`Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.`<br>

`MySQL [(none)]> `<br>

Your setup is complete. Remember to stop both your MySQL VM and JupyterLab instance when you are done with this setup.  
 