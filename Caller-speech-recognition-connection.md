Example of voice recognition connection after caller recognition
-------------------------------------------------------------
In general, AI speakers use keyword recognition as a starting point for accepting commands. In other words, after the keyword recognition, it gets some voice commands. For example, "기가지니, Let me know the weather today." Example ex7_kwsstt.js is an example of node.js that allows speech recognition after keyword recognition.
<pre><code>
    const record=require('node-record-lpcm16');
    const mplayer=require('mplayer');
    const aikit=require('./aimakerskitutil');
    const ktkws=require('./ktkws');
    const player=new mplayer();

    const client_id='';
    const client_key='';
    const client_secret='';
    const json_path='';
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

    let mode=0;//0:kws, 1:stt -->(1)
    let ktstt=null;
    mic.on('data',(data)=>{
            if(mode===0){ -->(2)
                    result=ktkws.pushBuffer(data);
                    if(result===1) { -->(3)
                            console.log("KWS Detected");
                            player.openFile('../data/sample_sound.wav');
                            setTimeout(startStt,1000);
                            startStt();
                    }
            } else { -->(3)
                    ktstt.write({audioContent:data});
            }
    });
    console.log('say :'+kwstext[kwsflag]);
    function startStt(){
            ktstt=aikit.getVoice2Text();
            ktstt.on('error',(error)=>{
                console.log('Error:'+error);
            });
            ktstt.on('data',(data)=>{
                    console.log('stt result:'+JSON.stringify(data));
                    if(data.resultCd!==200) mode=0;
            });
            ktstt.on('end',()=>{
                    console.log('stt text stream end');
                    mode=0; //-->(5)
            });
            ktstt.write({reqOptions:{mode:0,lang:0}});
            mode=1; //-->(4)
    };
</code></pre>
For keyword recognition and speech recognition, refer to the explanation of the above example code. The key to this example is to use the mode parameter to determine whether to send the voice data captured by the microphone to the keyword recognition module according to this mode, and to use the voice recognition data according to the situation. In (1), we declare a variable named mode and let it determine where to transfer the speech recognition data according to this value. If Mode is 0, it is sent to the keyword recognition module. If it is 1, it is transmitted to the speech recognition object. (2), the microphone capture data is basically transmitted to the keyword recognition module. When the keyword is recognized, the microphone data is transmitted to the speech recognition object to be recognized as speech. When the keyword is recognized in step (3), a sample sound is output as a result of recognition, and speech recognition is started in 1 second. When the speech recognition is started in step (4), the mode is changed to 1 to transmit the microphone input to the speech recognition object. When the speech recognition is finished in step (5), the mode is changed to 0 so that the microphone recognition module receives the microphone input.