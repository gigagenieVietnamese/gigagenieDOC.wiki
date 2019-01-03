# preparation
After applying for developer in developer portal, get client.json. client.json is a json file with the information needed to use AI.Makers.Kit. The example downloads the example source code from RaspberryPie's terminal as follows:

>`$ git clone https://github.com/gigagenie/ai-makers-kit`

# Preparing to run the Node.js example
1. Installing node.js / Install node.js version 8 as follows
>
```
$ sudo apt-get remove nodered -y
$ sudo apt-get remove nodejs nodejs-legacy -y
$ sudo apt-get remove npm –y
```
Install node.js version 8 as follows
>
```
$ curl –sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
$ sudo apt-get install nodejs -y
```
2. Install the node.js library
>
```
$ cd ai-makers-kit
$ cd nodejs
$ npm install
```
