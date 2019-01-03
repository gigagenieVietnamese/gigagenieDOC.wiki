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

3. Install 'mplayer' for playing sound files and 'arecord' for recording
>
```
$ sudo apt-get install mplayer –y
$ sudo apt-get install alsa-utils
```


# Preparing to run the Python example
1. Installing 'PyAudio' and 'GRPC' libraries
>
```
$ cd ai-makers-kit
$ cd python
$ sudo apt-get install libasound-dev
$ sudo apt-get install libportaudio0 libportaudio2 libportaudiocpp0 portaudio19-dev
$ sudo apt-get install python-pip
$ sudo pip install pyaudio
$ sudo pip install grpcio grpcio-tools
```
2. Install keyword recognition module
>
```
$ cd install
$ sudo python –m easy_install ktkws-1.0.1-py2.7-linux-arm7l.egg
```
For more information on the AI ​​Makers Kit for Python, see [here](https://github.com/gigagenie/ai-makers-kit/blob/master/python/README.md).
