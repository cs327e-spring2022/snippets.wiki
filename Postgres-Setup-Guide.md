Follow this guide to set up your Postgres environment for this class.

1. Go to the [GCP console](https://console.cloud.google.com/). 
1. From the nav menu, click on **SQL** and then click on Create Instance. 
1. From the create an instance screen, click on **Choose PostgreSQL**. 
1. Name your Postgres instance. For example, pg. 
1. Set a root password. Make sure you remember it!
1. For region, choose us-central1 (Iowa).
1. For Zone Availability, click Single and keep the primary zone as Any. 
1. For database version, select **PostgreSQL 13**. 
1. Click on Configuration options
1. Expand the Connectivity option and **uncheck Public IP** and **check Private IP**. 
1. Expand the Backups, recovery and high availability option and uncheck Enable point-in-time recovery. 
1. Don't make any other changes. 
1. Click the Create button to create your Postgres instance. 
1. While your instance is coming up, go to Vertex AI and start up your Jupyter notebook instance. 
1. In your notebook, open a terminal window and run the following commands:
1. `sudo apt update`
1. `sudo apt -y install gnupg2`
1. `wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`
1. `echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" |sudo tee /etc/apt/sources.list.d/pgdg.list`
1. `sudo apt update`
1. `sudo apt -y install postgresql-client-13`
1. Create a `.bash_profile` file on Jupyter Notebook ([similar to creating the cnf file](https://github.com/cs327e-fall2021/snippets/wiki/Creating-.my.cnf-file)) with the following lines:

`export PGDATABASE=postgres`<br>
`export PGHOST={private IP}`<br>
`export PGPORT=5432`<br>
`export PGUSER=postgres`<br>
`export PGPASSWORD={password}`<br>

16. Run `source .bash_profile` to set the environment variables or just open a new terminal window.
17. Run `psql` to bring up the postgres client. If your output looks like this, your Postgres setup is complete. 

`jupyter@python:~$ psql`<br>
`psql (13.5 (Debian 13.5-1.pgdg100+1), server 13.4)`<br>
`SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, bits: 256, compression: off)`<br><br>
`Type "help" for help.`

`postgres=>`<br>

18. Once you have tested connectivity, please remember to stop your Postgres instance and your Jupyter instance. If you leave those resources running, you will quickly run out of credits! 