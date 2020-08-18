### Update the system
`$ sudo apt update && sudo apt upgrade -y`

### Install the required software
`$ sudo apt install git python3 python3-dev python3-pip python3-mysqldb python3-setuptools python3-virtualenv automake libfuzzy-dev libssl-dev libffi-dev mysql-server libmysqlclient-dev`

### Create a database user for Freki
```
$ sudo mysql_secure_installation
$ sudo mysql -u root -p

mysql> CREATE USER 'freki'@'localhost' IDENTIFIED BY 'yourpassword';
mysql> GRANT ALL PRIVILEGES ON * . * TO 'freki'@'localhost';
mysql> FLUSH PRIVILEGES;
mysql> exit
```

### Clone Freki's latest version
`$ git clone https://github.com/crhenr/freki.git`

### Create a folder to store the uploaded samples
```
$ sudo mkdir /opt/freki
$ sudo chown -R youruser:usergroup /opt/freki
```

### Create and start a new virtualenv
```
$ cd freki/freki
$ virtualenv venv
$ source venv/bin/activate
```

### Install the Python requirements
```
(venv) $ pip3 install -r requirements.txt
(venv) $ pip3 install mysqlclient
```

### Export the required environment variables
```
(venv) $ export FREKI_MYSQL_HOST="localhost"
(venv) $ export FREKI_MYSQL_PASSWORD="yourpassword"
(venv) $ export FREKI_SECRET_KEY="yoursecretkey"
```

### Run Freki!
```
(venv) $ python3 run.py

or

(venv) $ gunicorn --bind 0.0.0.0:5000 run:app
```