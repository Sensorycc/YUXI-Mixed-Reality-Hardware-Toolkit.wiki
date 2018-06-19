Setting up your own space brew server is easy and fun and it can make it much easier when you are making things to connect lines without having to find your publishers and subscribers amoung so many and you can set one up so you can work on Spacebrew where ever you go without connecting to the public sandbox.

### 1. Download the files
There are two ways you can download the space brew server. https://github.com/Spacebrew/spacebrew or contained withing the Mixed Reality Hardware Toolkit. Once you have downloaded the folder or cloned it from github navigate to the folder you have downloaded. With the Mixed Reality Hardware Toolkit go to this folder within Spacebrew -> spacebrew-master 

### 2. Install Dependencies  
* Download and install [Node.js](http://nodejs.org)  
* Clone the repo from github  
* Install the dependencies using node packaged modules   
    - `npm install`
  
### 3. Run the Server  
* Open terminal and navigate to the base directory of the spacebrew server  
* Run the server by using `node node_server_forever.js`  
  
`node_server_forever.js` vs `node_server.js`
The first of these two files runs node using the forever-monitor node utility. This utility relaunches the spacebrew server if it crashes and it saves logs of the standard output from the spacebrew server to log files in the data/logs directory.
