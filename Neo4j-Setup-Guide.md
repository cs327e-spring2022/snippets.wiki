Follow this guide to set up your Neo4j environment for this class. 

**Run these commands on your JupyterLab notebook instance:**

1. Start up your JupyterLab instance and open a terminal window. Run the following commands in the terminal:

2. Install OpenJDK: <br>
`echo 'deb http://ftp.debian.org/debian stretch-backports main' | sudo tee /etc/apt/sources.list.d/stretch-backports.list` <br>
`sudo apt update` <br>
`sudo apt install openjdk-11-jdk` <br>
`java -version`

Expected output: <br>
`(base) jupyter@python:~$ java -version` <br>
`openjdk version "11.0.14" 2022-01-18` <br>
`OpenJDK Runtime Environment (build 11.0.14+9-post-Debian-1deb10u1)` <br>
`OpenJDK 64-Bit Server VM (build 11.0.14+9-post-Debian-1deb10u1, mixed mode, sharing)` <br>
`(base) jupyter@python:~$` <br>

3. Get Neo4j binaries: <br>
`gsutil cp gs://cs327e-open-access/neo4j-community-4.3.3-unix.tar .`<br>
`tar -xvf neo4j-community-4.3.3-unix.tar`<br>

4. Add neo4j to your PATH by adding this line to your .bash_profile (not on your terminal): <br>

`export PATH=$PATH:/home/jupyter/neo4j-community-4.3.3/bin`<br>

5. Run `source .bash_profile` to reload your PATH. <br>

6. Start the Neo4j instance:<br>
`neo4j console`<br>

Expected output: <br>
`(base) jupyter@notebook:~$ neo4j console`<br>
`Directories in use:`<br>
`home:         /home/jupyter/neo4j-community-4.3.3`<br>
`config:       /home/jupyter/neo4j-community-4.3.3/conf`<br>
`logs:         /home/jupyter/neo4j-community-4.3.3/logs`<br>
`plugins:      /home/jupyter/neo4j-community-4.3.3/plugins`<br>
`import:       /home/jupyter/neo4j-community-4.3.3/import`<br>
`data:         /home/jupyter/neo4j-community-4.3.3/data`<br>
`certificates: /home/jupyter/neo4j-community-4.3.3/certificates`<br>
`licenses:     /home/jupyter/neo4j-community-4.3.3/licenses`<br>
`run:          /home/jupyter/neo4j-community-4.3.3/run`<br>
`Starting Neo4j.`<br>
`2021-10-29 14:43:25.252+0000 INFO  Starting...`<br>
`2021-10-29 14:43:27.162+0000 INFO  ======== Neo4j 4.3.3 ========`<br>
`2021-10-29 14:43:28.907+0000 INFO  Initializing system graph model for component 'security-users' with version -1 and status UNINITIALIZED`<br>
`2021-10-29 14:43:28.913+0000 INFO  Setting up initial user from defaults: neo4j`<br>
`2021-10-29 14:43:28.913+0000 INFO  Creating new user 'neo4j' (passwordChangeRequired=true, suspended=false)`<br>
`2021-10-29 14:43:28.922+0000 INFO  Setting version for 'security-users' to 3`<br>
`2021-10-29 14:43:28.925+0000 INFO  After initialization of system graph model component 'security-users' have version 3 and status CURRENT`<br>
`2021-10-29 14:43:28.928+0000 INFO  Performing postInitialization step for component 'security-users' with version 3 and status CURRENT`<br>
`2021-10-29 14:43:29.183+0000 INFO  Bolt enabled on localhost:7687.`<br>
`2021-10-29 14:43:29.975+0000 INFO  Remote interface available at http://localhost:7474/`<br>
`2021-10-29 14:43:29.977+0000 INFO  Started.`<br>

**Before running steps 7 and 8, open up a new terminal in your notebook. Then, run the following commands in the new terminal without closing the first one.**

7. Set DB Password: <br>
`neo4j-admin set-initial-password neo4j` <br>
**NOTE: If the above command does not work, double check your .bash_profile to make sure it is updated per step 4. <br>

8. Test Database Connection: <br>
`cypher-shell -u neo4j -p neo4j` <br>

When prompted to change your password, enter a new password. Make sure you remember it. <br> 

Expected output:<br>
`(base) jupyter@notebook:~$ cypher-shell -u neo4j -p neo4j`<br>
`Password change required`<br>
`new password: ******`<br>
`Connected to Neo4j using Bolt protocol version 4.3 at neo4j://localhost:7687 as user neo4j.`<br>
`Type :help for a list of available commands or :exit to exit the shell.`<br>
`Note that Cypher queries must end with a semicolon.`<br>
`neo4j@neo4j>`<br>

If your connection failed, troubleshoot and resolve before continuing. <br>

_After you set a new password, make sure you change the content following "-p" to your password in step 8 for future connections._

_The following section is **optional**. If you want to graphically visualize your Neo4j database, follow the next few steps. They will need to be run on your laptop or desktop computer. Note: these steps have been tested on OSX, but not Windows. Warning: If you are a Windows user, you may run into some unexpected issues._ 

9. Set up SSH tunnel for accessing Neo4j Browser:
- Install the Cloud SDK for your OS. Use the interactive installer from [here](https://cloud.google.com/sdk/docs/downloads-interactive).<br>
- Open a terminal (OSX) or command-line window (Windows) and run `gcloud init`. Go through the prompts by entering your project_id and authenticating with your gmail account. <br>
- Set these 3 environment variables:<br>
  `export PROJECT_ID={your_project_id}` (e.g. cs327e-fa2021)<br>
   `export ZONE={your_zone}` (e.g. us-central1-a)<br>
  ` export JUPYTERLAB=<your_jupyterlab_instance>` (e.g. notebook)<br>

Note: The `export` command won't work on Windows. On Windows, you'll need to use `setx` instead: <br>

`setx PROJECT_ID "{your_project_id}"` <br>
`setx ZONE "{your_zone}"` <br>
`setx JUPYTERLAB "{your_jupyter_instance}"` <br> 

- Set up SSH tunnel: <br>
`gcloud compute ssh --project $PROJECT_ID --zone $ZONE $JUPYTERLAB -- -L 7474:localhost:7474 -L 7687:localhost:7687 ` <br>

Expected output:<br>
`$ export PROJECT_ID=cs327e-fa2021` <br>
`$ export ZONE=us-central1-a` <br>
`$ export JUPYTERLAB=notebook` <br>
`$ gcloud compute ssh --project $PROJECT_ID --zone $ZONE $JUPYTERLAB -- -L 7474:localhost:7474 -L 7687:localhost:7687` <br>
`Updating project ssh metadata...⠹Updated [https://www.googleapis.com/compute/v1/projects/cs327e-fa2021]. ` <br>                
`Updating project ssh metadata...done. ` <br>                                                                                   
`Waiting for SSH key to propagate.` <br>
`Warning: Permanently added 'compute.2211384406573025853' (ED25519) to the list of known hosts.` <br>
`======================================` <br>
`Welcome to the Google Deep Learning VM` <br>
`======================================` <br>

`Version: common-cpu.m78` <br>
`Based on: Debian GNU/Linux 10 (buster) (GNU/Linux 4.19.0-18-cloud-amd64 x86_64\n)` <br>

`Resources:` <br>
` * Google Deep Learning Platform StackOverflow: https://stackoverflow.com/questions/tagged/google-dl-platform` <br>
` * Google Cloud Documentation: https://cloud.google.com/deep-learning-vm` <br>
` * Google Group: https://groups.google.com/forum/#!forum/google-dl-platform` <br>

`To reinstall Nvidia driver (if needed) run:` <br>
`sudo /opt/deeplearning/install-driver.sh` <br>
`Linux notebook 4.19.0-18-cloud-amd64 #1 SMP Debian 4.19.208-1 (2021-09-29) x86_64` <br>

`The programs included with the Debian GNU/Linux system are free software;` <br>
`the exact distribution terms for each program are described in the` <br>
`individual files in /usr/share/doc/*/copyright.` <br>

`Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent` <br>
`permitted by applicable law.` <br>
`scohen@notebook:~$` <br>

If you get any errors, stop and debug. 

- Open your favorite browser and go to [http://localhost:7474](http://localhost:7474)

![](https://github.com/cs327e-spring2021/snippets/blob/main/neo4browser.png)

**Very important:** each time you restart your Jupyter notebook instance, you'll also need to start up Neo4j using the `neo4j console` command and optionally create an SSH tunnel using the `gcloud compute ssh` command if you want to use the Neo4j GUI.  