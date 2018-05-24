Install RethinkDb 
> c:\Users\eric\workspace\rethinkdb-2.3.6

Create data directory
> mkdir c:\Users\eric\workspace\rethinkdb-2.3.6

Startup RethinkDb specify data directory 
> rethinkdb.exe -d c:\Users\eric\workspace\rethinkdb-2.3.6\data


Download and install Node.js (Javascript runtime for server side scripts)
https://nodejs.org/en/download/
Windows Installer 64-bit
downloaded file:  node-v8.11.2-x64.msi

Install Node.js - double click on node-v8.11.2-x64.msi in Downloads directory
Used all default settings

Install the rethinkdb javascript driver with Node.js Package Manager (npm)

Open up a new cmd.exe command shell
> npm install rethinkdb
[...a bunch of warning print out, ingnore for now...]
+ rethinkdb@2.3.3
added 2 packages in 1.493s

You can run node from the command line by simply typing 'node'.  This brings you to a promt into which you can enter javascript to execute in the shell.  For example, you can run a simple web server in node that returns 'Hello World!' to a browser in the following way:

Type the following into a cmd shell:

C:\Users\eric\workspace>node

This opens up a Node command-line interface, copy and paste the following lines of code into the command line interface and hit enter.  Note this sample uses the http module to service web requests.  It listens on localhost port 8888.

> var http = require('http');

> http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/html'});
     res.end('Hello World!');
 }).listen(8888);
 
 After this you open up a browser, type in http://localhost:8888
  - you should see Hello World! as the response
  
  
More typically, Node.js functionality is kept in *.js files and run as a file in the node shell.


Start using the W3Schools Node.js tutorial
 https://www.w3schools.com/nodejs/nodejs_intro.asp


 

 