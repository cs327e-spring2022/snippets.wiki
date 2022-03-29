Follow this guide to set up your MongoDB environment for this class. 

1. Start up your Jupyter notebook instance and open a terminal window. Run the following commands in the terminal:<br>
2. `wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -`<br>
3. `echo "deb http://repo.mongodb.org/apt/debian buster/mongodb-org/5.0 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list`<br>
4. `sudo apt-get update`<br>
5. `sudo apt-get install -y mongodb-org`<br>

Note: #3 is one command (i.e. `/etc/apt/sources.list.d/mongodb-org-5.0.list` is a parameter to `tee`). <br>

Start up MongoDB (mongod service):<br>
6. `sudo systemctl start mongod`<br>
7. `sudo systemctl status mongod`<br>
8. `sudo systemctl enable mongod`<br>

Start using Mongo via the `mongo` shell:<br>
9. `mongo`<br>

Expected output:<br>
`(base) jupyter@notebook:~$ mongo`<br>
`MongoDB shell version v5.0.6`<br>
`connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb`<br>
`Implicit session: session { "id" : UUID("a1e65f9b-26b0-4a98-8a06-837b7c210ec0") }`<br>
`MongoDB server version: 5.0.6`<br>
`...`<br>

**If you see any errors (instead of the output above), stop here and debug.** <br>

Run the following commands in the mongo shell:<br>
10. `db`<br>
11. `use mydb`<br>
12. `db.mycoll.insertOne({ x: 1, y: 2, z: "hi" })`<br>
13. `show collections`<br>
14. `db.mycoll.find()`<br>
15. `exit`

You are done! Don't forget to stop your JupyterLab instance. 