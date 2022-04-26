Follow this guide to set up your Postgres 13 environment for the Final Project of this course. 

**VM Creation:**
1. From the GCP console, click on Compute Engine and VM instances.
1. Click on the CREATE INSTANCE button at the top of the page.
1. In the name field, replace _instance-1_ with _postgres-final-project_. This will be the name of your instance. 
1. For the region field, choose _us-central1_ and _us-central1-a_ for the zone. 
1. Under series, select _N1_. For the machine type, choose _n1-standard-8_.
1. In the boot disk section, change the boot disk type to _SSD persistent disk_ and _50GB_ for its size. 
1. In the Identity and API access section, make sure the service account selected is _Compute Engine default service account_. 
1. In the Access scopes field, choose _Allow full access to all Cloud APIs_. 
1. In the Firewall section, check off _Allow HTTP traffic_ and _Allow HTTPS traffic_.
1. Click the CREATE button at the bottom of the page to create your VM instance. 
1. Once your VM has been created, click on _SSH_ in the Connect field. This should bring up a new browser window with your SSH session. 

**Postgres Installation:**
1. Run the following commands in your SSH session:
1. `sudo apt update`
1. `sudo apt -y install gnupg2`
1. `sudo apt -y install wget`
1. `wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`
1. `echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list`
1. `sudo apt update`
1. `sudo apt -y install postgresql-13 postgresql-client-13`
1. `sudo pg_ctlcluster 13 main start`
1. `sudo pg_ctlcluster 13 main status`

Expected output:<br>
`pg_ctl: server is running (PID: 5835)`<br>
`/usr/lib/postgresql/13/bin/postgres "-D" "/var/lib/postgresql/13/main" "-c" "config_file=/etc/postgresql/13/main/postgresql.conf"`<br>

1. `sudo systemctl enable postgresql`

**Create Postgres User:**
1. `sudo su - postgres`
1. `psql`
1. `alter user postgres with password 'your_password';` (replace your_password with an actual password)

Expected output:<br>
`ALTER ROLE`<br>
`postgres=#`<br>

1. `\q`
1. `exit`

**Configure Postgres to accept remote connections:**
1. `sudo vim /etc/postgresql/13/main/postgresql.conf` and under the `CONNECTIONS AND AUTHENTICATION` section add this line to the file:
`listen_addresses = '*'`<br>
1. `sudo vim /etc/postgresql/13/main/pg_hba.conf` and add this line to the file under section `IPv4 connections` (you can use tab to line up text):
`host    all             all             0.0.0.0/0               md5`
1. `sudo pg_ctlcluster 13 main restart`

**Test connection from JupyterLab:**
1. Close your ssh window and go back to the GCP console.
1. In the VM instances screen, copy the internal IP address of your VM instance. 
1. Start up your JupyterLab instance and open a terminal window.
1. Open the .bash_profile file and edit the PGHOST entry by replacing the IP address with the IP address of your VM and update the password to the one you set in your ssh session.
1. Run `source .bash_profile` in the terminal
1. Run `psql` in the terminal to connect to your Postgres database.

Expected output:<br>
`(base) jupyter@notebook:~$ psql`<br>
`psql (11.14 (Debian 11.14-0+deb10u1), server 13.5 (Debian 13.5-1.pgdg100+1))`<br>
`WARNING: psql major version 11, server major version 13.`<br>
         `Some psql features might not work.`<br>
`SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, bits: 256, compression: off)`<br>
`Type "help" for help.`<br>

`postgres=#`<br>

Your setup is complete. Remember to stop your new Postgres VM and JupyterLab instance when you are done with the setup. 