# Deployment Guide to production server on Ubuntu 20.04

### Summary
### 1. Installation of required dependencies
### 2. MongoDB installation
### 3. Create and configure the Node.js application
### 4. PM2 Install
### 5. Install Nginx as a reverse proxy server

# 1. Installation of required dependencies

Install Git `$ sudo apt install git`

Update package repository `$ sudo apt update`

Install Node `$ sudo apt install nodejs`

Install npm `$ sudo apt install npm`

To verify that Node.js was installed correctly, check the installed version with the `node -v` command

# 2. MongoDB installation

* ### Import the public key used for the package manager system
`$ wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -`

It should response **OK**

However, if a error code is received indicating that `gnupg` it's not installed you can:
  
1. Install `gnupg` and libraries using
`$ sudo apt-get install gnupg`

2. Once installed, retry imorting key

* ### Create a list file for MongoDB
Create the file `/etc/apt/sources.list.d/mongodb-org-5.0.list` for Ubuntu 20.04

`$ echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list`

* ### Update package manager e install MongoDB
Update system package manager index
`$ sudo apt-get update`

Install MongoDB package
`$ sudo apt-get install -y mongodb-org`

* ### Start MongoDB
`$ sudo systemctl start mongod`

In case you get **“Failed to start mongod.service: Unit mongod.service not found.”** error, execute the next command: 
`$ sudo systemctl daemon-reload`

After that retry to start again mongoDB.

Check MongoDB has started successfully `$ sudo systemctl status mongod`

To ensure that MongoDB starts when the system restarts use the following command: `$ sudo systemctl enable mongod`

> **Port by default of MongoDB: 27017**

