# Voice Synthesis
The speech synthesis provides synthesized voice file of WAV type for Korean text. It is synthesized by KT AI Server using GRPC protocol and provided as a call function in aimakerskitutil module. A detailed description of the GRPC API can be found in (ㅇㅇ). Speech synthesis is a method of generating a URL capable of playing a wav file or receiving a stream data itself.

1. Example of URL generation method The following example shows how to generate a URL.
```
const aikit=require('./aimakerskitutil');
 const client_id='';
 const client_key='';
 const client_secret='';
 const json_path='';
 const cert_path='../data/ca-bundle.pem';
 const proto_path='../data/gigagenieRPC.proto';
 //aikit.initialize(client_id,client_key,client_secret,cert_path,proto_path);
 aikit.initializeJson(json_path,cert_path,proto_path);
 aikit.getText2VoiceUrl({lang:0,text:'안녕하세요. 만나서 반갑습니다.'},(err,msg)=>{ //--> (1)
         console.log('err:'+JSON.stringify(err)+' msg:'+JSON.stringify(msg));
 })
```
As in (1), set the language option when calling getText2VoiceUrl (Korean if lang is 0), and set the option to set the text to be synthesized. Returns the url that can be played as the result of the call, which is a temporary url that is valid for one minute. In other words, it must play immediately. If Err is null, it is normal and err is null.

2. Method of receiving stream Voice-synthesized WAV data can be transmitted as a result of a call.
```
const Speaker=require('speaker'); //--> (1)
 const pcmplay=new Speaker({
         channels:1,
         bitDepth:16,
         sampleRate:16000
 });

 const aikit=require('./aimakerskitutil');
 const client_id='';
 const client_key='';
 const client_secret='';
 const json_path='';
 const cert_path='../data/ca-bundle.pem';
 const proto_path='../data/gigagenieRPC.proto';

 //aikit.initialize(client_id,client_key,client_secret,cert_path,proto_path);
 aikit.initializeJson(json_path,cert_path,proto_path);
 kttts=aikit.getText2VoiceStream({text:'안녕하세요. 반갑습니다.',lang:0,mode:0}); //--> (2)
 kttts.on('error',(error)=>{ //--> (3)
                 console.log('Error:'+error);
 });
 kttts.on('data',(data)=>{ //--> (4)
                 if(data.streamingResponse==='resOptions' && data.resOptions.resultCd===200) console.log('Stream send. format:'+data.resOptions.format);
                 if(data.streamingResponse==='audioContent') {
                         pcmplay.write(data.audioContent);
                 } else console.log('msg received:'+JSON.stringify(data));
 });
 kttts.on('end',()=>{ //--> (5)
         console.log('pcm end');
 });
 function finish(){
         console.log('tts played');
 };
 setTimeout(finish,5000); //--> (6)
```
In (1), a speaker module is fetched and generated for TTS stream data output. (2) sets the text to synthesize and calls the API. (3) is a function setting that is called when an error occurs when receiving a TTS stream. (4) is a code to process when TTS stream data is transmitted. When audioContent is received, it writes to the speaker object created in (1). (5) registers the code to be processed when the PCM data is transmitted as a callback. (6) waits for the completion of the output of the PCM data. Without this code, the process may end up in the output, and it may not print completely. The waiting time is adjusted according to the generated data.