# Wake-words-Voice Recognition-Conversation Connection
Generally, when a call is detected, the user's command is changed into a text in the voice recognition process, and the text has a procedure of interpreting the intention (conversation). Before proceeding with this example, check the following example.

* ex1_kwstest.js: KWS application example
* ex6_queryByVoice.js: Example of receiving conversational analysis results by voice
* ex7_kwsstt.js: Example of requesting voice recognition when a wake-words is detected
* ex4_getText2VoiceStream.js: Example of outputting TTS to speaker

Here is an example of a call-to-speech-conversation connection.

const record = require ('node-record-lpcm16'); const aikit = require ('. / aimakerskitutil'); const ktkws = require ('./ ktkws'); const Speaker = require ('speaker'); const fs = require ('fs');

```
//for playing pcm sound
const soundBuffer=fs.readFileSync('../data/sample_sound.wav');
const pcmplay=new Speaker({
	channels:1,
	bitDepth:16,
	sampleRate:16000
});


const client_id='';
const client_key='';
const client_secret='';
const json_path='./clientKey.json';
const cert_path='../data/ca-bundle.pem';
const proto_path='../data/gigagenieRPC.proto';

const kwstext=['기가지니','지니야','친구야','자기야'];
const kwsflag=parseInt(process.argv[2]);
let pcm=null;
function initMic(){
        return record.start({
                sampleRateHertz: 16000,
                threshold: 0,
                verbose: false,
                recordProgram: 'arecord',
        })
};
ktkws.initialize('../data/kwsmodel.pack');
ktkws.startKws(kwsflag);
let mic=initMic();

//aikit.initialize(client_id,client_key,client_secret,cert_path,proto_path);
aikit.initializeJson(json_path,cert_path,proto_path);

let mode=0;//0:kws, 1:queryByVoice
let ktstt=null;
mic.on('data',(data)=>{
	if(mode===0){ //1)
		result=ktkws.pushBuffer(data);
		if(result===1) { //2)
			console.log("KWS Detected");
			pcmplay.write(soundBuffer);
			setTimeout(startQueryVoice,1000); // 3)
		}
	} else {
    		ktstt.write({audioContent:data}); //4)
	}
});
console.log('say :'+kwstext[kwsflag]);

function startQueryVoice(){
	ktstt=aikit.queryByVoice((err,msg)=>{
		if(err){
			console.log(JSON.stringify(err));
			mode=0;
		} else {
			console.log('Msg:'+JSON.stringify(msg));
			const action=msg.action[0];
			if(action){
				const actType=action.actType;
				const mesg=action.mesg;
				console.log('actType:'+actType+' mesg:'+mesg);
				//5)
				if(actType==='99' || actType==='601' || actType==='631' || actType==='607' || actType==='608' || actType==='606'){
					//6)
					let kttts=aikit.getText2VoiceStream({text:mesg,lang:0,mode:0});
					kttts.on('error',(error)=>{
						console.log('Error:'+error);
					});
					//7)
					kttts.on('data',(data)=>{
						if(data.streamingResponse==='resOptions' && data.resOptions.resultCd===200) console.log('Stream send. format:'+data.resOptions.format);
						if(data.streamingResponse==='audioContent') {
							pcmplay.write(data.audioContent);
						} else console.log('msg received:'+JSON.stringify(data));
					});
					kttts.on('end',()=>{
						console.log('pcm end');
						mode=0;//9)
					});
				} else mode=0//9)
			} else mode=0;//9)
		}
	});
	ktstt.write({reqOptions:{lang:0,userSession:'12345',deviceId:'D06190914TP808IQKtzq'}});
	mode=1;//8)
};
```
This example also has a mode variable that distinguishes whether the mic input is passed to the kws module or the queryByText, as ex7_kwsstt.js. If mode is 0, it sends the microphone input to kws module. If mode is 1, it sends it to queryByText.

1. Pass the microphone input to kws module.
1. If the wake-words is detected here, it outputs a sample sound.
1. After a second, call the startQueryVoice function.
1. If this is not the current kws detection mode (mode === 1), PCM data is transmitted to queryByText.
1. Here, in the queryByText result, the distinction of the special area such as general chat can be distinguished by the actType. The types according to 'actType' are as follows
* actType == 99: General chat (eg Hi, who is president of Korea)
* actType == 601: Knowledge QA (eg What is Nguyen Quang Hai's real name)
* actType == 631: Time (for example, what time is it now)
* actType == 607: date (eg today is the day)
* actType == 608: Day of week (for example, what day is today)
* actType == 606: exchange rate (eg how much is the euro)
6. If it is a special area analysis, it converts the text into PCM data (TTS call).
6. Process TTS data.
6. Change mode to 1 so that queryByText receives the microphone input.
6. Allows the KWS module to receive microphone input at the end of queryByText.