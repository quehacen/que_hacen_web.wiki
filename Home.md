Welcome to the que_hacen_web wiki!

# **Installation of Nodejs on Ubuntu**

Execute command on terminal to install Nodejs

`sudo apt-get update`

`sudo apt-get install nodejs`

install Nodejs NPM 
If the package in the repositories suits your needs, this is all that you need to do to get set up with Node.js. In most cases, you'll also want to also install npm, which is the Node.js package manager. You can do this by typing:

`sudo apt-get install npm`

# **Installation of Nodejs on Centos**

Execute command on terminal to install Nodejs
Now, we pick the latest compressed source archive from Node.js website at http://nodejs.org/download/.

`wget http://nodejs.org/dist/v0.10.4/node-v0.10.4.tar.gz`

We could and should replace the url and use the more recent version of node.js, if there is one. Next, we are uncompressing the source files and move into that directory.

`tar zxf node-v0.10.4.tar.gz`
`cd node-v0.10.4`


There are a few packages that we need to download from the CentOS repositories in order to compile the code. Use yum to get these now:

`sudo yum install gcc gcc-c++`


Now the source for Node.js is extracted and we're in the source directory. We can now prepare our compiler commands, by executing the configure script:

`./configure`

It will read the properties of our system to prepare compiler flags. Ie. it could be a system architecture (32/64bit, CPU specific flags etc). With it, we're ready to actually compile the source now. To do that, just type:

`make`

`make install`


install Nodejs NPM 
If the package in the repositories suits your needs, this is all that you need to do to get set up with Node.js. In most cases, you'll also want to also install npm, which is the Node.js package manager. You can do this by typing:

`sudo yum install epel-release`

`sudo yum install npm`

# **MongoDB installation on Centos**

For a refresher on editing files with vim

`vim /etc/yum.repos.d/mongodb.repo`

Option A: If you are running a 64-bit system, add the following information to the file you’ve created, using i to insert:

[mongodb]
name=MongoDB Repository
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64/
gpgcheck=0
enabled=1

Option B: If you are running a 32-bit system, add the following information to the file you’ve created, using i to insert:

[mongodb]
name=MongoDB Repository
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/i686/
gpgcheck=0
enabled=1


Now Install MongoDB Yum

`yum install mongo-10gen mongo-10gen-server`

after installation , start mongodb on service


`service mongod start`


***

# **que_hacen_api**

Git clone the repository

`git clone git://github.com/quehacen/que_hacen_api.git`

` cd que_hacen_api/`

or download ZIP

`https://github.com/quehacen/que_hacen_api/archive/master.zip`


Install all this application packages

`npm install` 


start this application as backend services 

`nohup node index.js &`

or

if you want to use watch dog use forever Node module
read the documentation about Forever NPM (https://www.npmjs.com/package/forever)

`npm install forever -g`

`forever start index.js`

