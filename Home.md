# Welcome to the Tableau AngelJS wiki!

***

# Technologies:
* [NodeJS](https://nodejs.org/en/) 
* npm
* [Express](https://expressjs.com/) 
* [ejs](https://ejs.co/)
* [Socket.IO](https://socket.io/) - .on .emit
* [RethinkDB](https://rethinkdb.com/) (nosql)
* python
* [sfdx-cli](https://developer.salesforce.com/tools/sfdxcli)
* docker

# Preparation

## 0. Download this repository
1. download git and install  
https://git-scm.com/downloads

2. Create a local project folder (this will be your working directory)  
`mkdir c:\myproject`

3. Download the source files and folders from the github  
`git clone https://github.com/3supower/Tableau-AngelJS.git`

## 1. NodeJS
1. download NodeJS and install  
https://nodejs.org/en/download/

2. Create a project folder in your choice<br/>
`mkdir c:\myproject`<br/>
`cd c:\myproject\`

2. Install necessary node packages using npm in global repository  
`npm install -g http-server express-generator npx`

3. Generate Express skeleton files/folders using ejs  
`npx express --view=ejs angeljs`

4. Install default packages that are necessary to run NodeJS web server  
`cd angeljs && npm install`

5. Installing necessary packages for this projects  
`npm install socket.io rethinkdb --save`



